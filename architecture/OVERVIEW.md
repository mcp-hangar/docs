# Architecture

> **New to this?** [What is a policy enforcement plane?](https://mcp-hangar.io/learn/what-is-a-policy-enforcement-plane) is the concept behind this page.

## Overview

MCP Hangar is **the MCP gateway that refuses pinned tools when they change, holds the calls you choose for approval, and controls server egress on Kubernetes**. Every
tool call an agent makes runs through one deterministic allow/deny path before it
reaches an upstream MCP server. Enforcement is rule-based and deterministic —
there are no anomaly scores and no baseline to train. MCP Hangar is MIT-licensed
and self-hosted; there is no SaaS, managed, or enterprise tier.

Enforcement is delivered across **two distinct planes**:

- **The per-request enforcement plane** (core, `mcp-hangar` on PyPI) — an ordered
  pipeline of controls that fires on every synchronous `tools/call`, ending with
  an L7 egress-policy gate immediately before the wire.
- **The deploy-time admission plane** (the operator, `mcp-hangar-operator`) —
  Kubernetes admission webhooks and network policy that decide, at pod/CR
  admission time, whether a workload may exist and where it may talk. This is a
  *different plane and a different temporal moment* from the per-request path.

A third capability — a **governed async task relay with a mid-flight consent
gate** — shipped in 2.0 (see below).

Beyond enforcement, MCP Hangar also manages MCP servers with explicit lifecycle,
health monitoring, and automatic cleanup — the machinery the enforcement path
runs on top of.

MCP Hangar is organized as a monorepo plus the operator:

| Package | Description | Location |
| --------- | ------------- | ---------- |
| **Core package** | Python library (PyPI: `mcp-hangar`) — enforcement pipeline, auth, compliance, approvals, integrations, persistence | `src/mcp_hangar/` |
| **Operator** | Kubernetes operator (Go) — admission webhooks, CRDs, network policy, MCPEgressPolicy controller | `mcp-hangar-operator` (separate repo) |

Since v1.3.0, the core is a single MIT-licensed package. The former `enterprise/`
package was absorbed into `src/mcp_hangar/`; features are no longer split by
license tier or gated by license keys.

**Key concepts:**

- **Enforcement pipeline** -- Ordered per-request controls on every tool call
- **Admission plane** -- Deploy-time pod registration, image-digest pinning, default-deny egress ([ADR-013](../adr/ADR-013-egress-policy-enforcement-model.md))
- **Egress L7 policy** -- Tool/argument-level allow/deny, the last gate before upstream
- **MCP servers** -- Subprocesses or containers exposing tools via JSON-RPC
- **State machine** -- COLD -> INITIALIZING -> READY -> DEGRADED -> DEAD
- **Health monitoring** -- Failure detection with circuit breaker
- **GC** -- Automatic shutdown of idle MCP servers
- **CQRS / Event Sourcing** -- Command/query separation; append-only event store ([Event Sourcing](EVENT_SOURCING.md))
- **Digest Pinning** -- SHA-256 tool-schema verification ([ADR-004](../adr/ADR-004-sep-1766-digest-pinning.md))
- **Interceptor Framework** -- Experimental pre/post hooks, off by default ([ADR-005](../adr/ADR-005-sep-1763-interceptor-compliance.md))

## The per-request enforcement pipeline (core)

Every governed synchronous `tools/call` funnels through a single chokepoint (the
batch executor; the front-door flat `tools/call` handler delegates to it to reuse
the exact same path). The controls fire in a **definite order** — this is a
pipeline, not a flat seam — and the egress L7 gate sits at the very end, inside
tool invocation, just before any bytes leave for the upstream:

| # | Control | Notes | Status |
| --- | --------- | ------- | -------- |
| 1 | **Identity / auth middleware** | Authenticates the request and binds the tenant (ASGI middleware, upstream of the pipeline) | v1.6.0 |
| 2 | **Tool-access authz** | Tenant/member scope check — is this caller allowed this tool? | v1.6.0 |
| 3 | **Tool-withdrawal check** | Per-tenant withdrawal of a previously exposed tool | v1.6.0 |
| 4 | **Tool-schema digest-pin verify** | SHA-256 pin over the tool's canonical schema; audit/warn/block, fails closed under block | v1.6.0 (opt-in) |
| 5 | **Circuit-breaker / health** | Two different things. A server's own breaker refuses the call. A group's breaker does not: nothing on the call path asks it, so a member still in rotation is still selected and still served, and the call is refused with `NoAvailableMemberError` only when no member is left in rotation | v1.6.0 |
| 6 | **Interceptor validators** | Empty unless `interceptors.validators` registers one (the built-in is `payload_size`) | v1.6.0 (experimental, **off by default**) |
| 7 | **Tenant budget** | Per-tenant concurrency and rate from `execution.tenant_limits`; nothing is limited without that section | 2.21.0 |
| 8 | **Approval gate (HITL)** | A tool matched by `tools.approval_list`, or by an L7 `requireApproval` rule, is **held** for a human decision (`approval_timeout_seconds`, default 300); denial or expiry refuses the call. Fails closed | 2.1.0 (reachable) |
| 9 | **Cold start** | Single-flight start of a cold or DEAD target; a digest pin that had to wait for the catalogue is checked once the server is up | |
| 10 | **Concurrency / backpressure** | Global + per-server semaphores | v1.6.0 |
| 11 | **Interceptor mutators (request)** | Argument rewriting; no configuration registers a mutator, so this is a no-op | v1.6.0 (experimental, off) |
| 12 | **Egress L7 policy** | **The last gate before the wire.** Tool-name globs + secret-pattern + payload-size scan; DENY or REQUIRE_APPROVAL. Evaluated inside tool invocation, before the `tools/call` reaches the upstream. It runs after the cold start, so a call it refuses can still have started a cold server | v1.6.0 |
| → | **Upstream MCP server** | Hangar-originated connection | |
| 13 | **Interceptor mutators (response)** + **response truncation** | Response-side mutators (none registered); batch truncation when `truncation.enabled` is set | v1.6.0 |

**Cross-cutting: audit & observability.** Every governed step emits both **domain
events** (on the event bus, persisted to the event store) and **OTel spans**
(`policy.check_access`, `approval_gate.check`, `concurrency.acquire`,
`command.send.InvokeToolCommand`, and the per-tool call span). Telemetry follows
the OTel GenAI/MCP semantic conventions (`gen_ai.tool.name`, `mcp.method.name`,
`gen_ai.operation.name`). See [Observability](../guides/OBSERVABILITY.md).

Notes and honest caveats:

- **Interceptors are experimental and off by default.** The validator/mutator
  pipelines register no interceptors out of the box; the public
  `interceptors/list` endpoints are conformance-shaped no-ops. Do not treat
  interceptors as a live enforcement control. See
  [Interceptor Framework](INTERCEPTOR_FRAMEWORK.md).
- **Every place a tool result is read or rewritten is inventoried** in
  [Tool-result surfaces](TOOL_RESULT_SURFACES.md), ahead of the upstream
  redesign of the `tools/call` result.
- **The HITL gate (step 8) prompts a human and waits — from 2.1.0 only.** The
  control existed and was unit-tested from v1.6.0, but on every shipped build no
  config key could put a tool behind it, the gate service was never constructed,
  and `GET /api/approvals` answered `500` while the gated call executed
  immediately ([#678](https://github.com/mcp-hangar/mcp-hangar/issues/678)). It is
  wired on all construction paths from 2.1.0, and a config that demands it
  without a gate service now refuses the boot rather than starting ungated. See
  [`approval_list`](../reference/configuration.md#holding-a-tool-for-a-human-approval_list).
- **The sync L7 `requireApproval` outcome goes to the same approval gate** (step 8),
  and a granted approval lets the call past the L7 verdict; `deny` still wins.
  Where no approval gate is configured it fails closed and blocks the call. The
  v2 relay consent gate (below) is not a human prompt: it fails closed on a
  decision the client volunteers by driving `tasks/update`.
- Deeper detail: [Front-Door Mode & Per-Tenant Tool Governance](../guides/FRONT_DOOR.md),
  [Egress Policy](../guides/EGRESS_POLICY.md), [Authentication & RBAC](../guides/AUTHENTICATION.md).

## The deploy-time admission plane (operator)

The operator enforces at Kubernetes pod/CR admission — a **separate plane** from
the per-request pipeline. It applies only in namespaces labeled
`mcp-hangar.io/enforce-egress=true` (opt-in, governed namespaces). The CRD API
version is `v1alpha2`. See [ADR-013](../adr/ADR-013-egress-policy-enforcement-model.md).

- **Pod-registration webhook** — denies a pod that claims to be an MCP server
  unless a registered `MCPServer` CR exists (validating, fail-closed). Since
  operator 0.17.5 it also gates pod updates: the `mcp-hangar.io/provider`
  label cannot be added or changed once a pod is admitted.
- **CR validation** — the structural rules on `MCPServer`, `MCPDiscoverySource`
  and `MCPEgressPolicy` (a container server needs an image and a remote one an
  HTTP(S) endpoint, durations are non-negative, CIDRs are well formed, a
  server's `spec.mode` and a policy's `spec.targetRef` are immutable) are CRD
  schema and CEL rules. The apiserver enforces them with or without the
  webhook (operator 0.17.6). The two rules that read an annotation, the
  wildcard-egress opt-in (`hangar.io/allow-unrestricted-egress`) and the
  image-digest policy, are ValidatingAdmissionPolicies since operator 0.17.22,
  so the apiserver enforces them with the webhook off as well; since 0.17.24
  they are the only enforcement of those two rules. The optional
  validating webhook keeps the cross-namespace ConfigMap check and regexp
  compilation for discovery sources, and admission warnings. `MCPEgressPolicy`
  has no webhook.
- **Image-digest pinning** — requires `image@sha256:...`; modes off/warn/block,
  read by the admission policy from its params ConfigMap (chart value
  `operator.imageDigestPolicy`). A server opts out with
  `hangar.io/allow-mutable-image: "true"`.
  (Distinct from the request-path *tool-schema* digest pin — different digest,
  different plane.)
- **Default-deny egress + L3/L4 network backstop** — restricts which hosts a
  server pod may reach. FQDN upstreams require the Cilium flavor.
- **MCPEgressPolicy controller** — compiles an `MCPEgressPolicy` CR and pushes the
  L7 policy down to the core engine, where it is enforced at the tool-invocation
  chokepoint (control #12 above). Whether core accepted the push is reported on
  the policy's `L7Delivered` condition (operator 0.17.5).

**End-to-end L7 egress enforcement is shipped.** The core L7 engine and REST
intake arrived in 1.6.0; the operator's MCPEgressPolicy controller compiles a
policy and delivers it to core, forwarding the policy `mode` to the compiled L7
payload, so a declared policy is enforced at the invocation chokepoint.

Which versions carry that, and the chart and image digests, are in the
[released-artifacts matrix](../operations/RELEASE_COMPATIBILITY.md) -- regenerated
from the registry, rather than restated here where it would go quietly out of
date.

## Governed async task relay + consent (shipped in 2.0)

A governed async-task capability **shipped in 2.0.0**; a plain
`pip install mcp-hangar` gets it. It is not in the closed 1.6.x line.
See [ADR-014](../adr/ADR-014-tasks-relay-with-governance.md) and
[Governed Tasks](../guides/GOVERNED_TASKS.md).

- **Relay with governance, not an executor.** Hangar never creates or runs tasks;
  it captures an upstream-returned task handle and governs it. There is no
  scheduler, job runner, or result store. Every relayed task is governed at relay
  time (`GovernedTaskStore` + a `TaskCreated` audit event). This supersedes the
  earlier relay-only stance ([ADR-008](../adr/ADR-008-tasks-relay-only.md)) in part.
- **Serving handlers**: the SEP-2663 set — `tasks/get` (outcome inlined, with
  pinned-digest re-verification before any payload is handed over),
  `tasks/update`, `tasks/cancel`. `tasks/result` and `tasks/list` are removed by
  the SEP and answer `-32601`.
- **Mid-flight consent gate** — an upstream `input_required` surfaces its
  `inputRequests` to the client, which answers by driving `tasks/update`. That
  update **is** the consent: gated before the answer reaches the upstream,
  consumed only on a confirmed relay, recorded as `TaskConsentDecided`. Hangar no
  longer elicits the client itself; that flow belonged to the 2025-11-25 wire.
- **Refused with the code the SEP specifies**: `-32601` on a legacy connection,
  `-32021` (with `requiredCapabilities`) for a modern client that did not declare
  the extension, `-32020` for a missing or contradictory `Mcp-Name`, `-32602` for
  an unknown or unowned task.
- Gated by the `relay_tasks_enabled` kill-switch, which defaults to **true**
  again: [ADR-015](../adr/ADR-015-vendored-task-wire.md) Decision 5 set the
  condition for reactivating it as the SEP-2663 shapes actually being served,
  and they are -- from vendored models rather than the SDK's frozen SEP-1686
  types.

Everything in this section is in the stable 2.0.0 release. It is absent from
the 1.6.x line, which rejects an upstream task handle with
`TaskRelayNotSupported`.

## Layer Structure (DDD + CQRS)

The Python core follows Domain-Driven Design with strict layer separation:

```
src/mcp_hangar/
+-- domain/           Core business logic (NO external dependencies)
|   +-- model/        Aggregates: MCP Server, McpServerGroup
|   +-- events/       Domain events
|   +-- exceptions.py Exception hierarchy
|   +-- value_objects/ McpServerId, McpServerMode, IdleTTL, ToolDigest, etc.
|   +-- policies/     Egress L7 policy engine (deterministic evaluate())
|   +-- services/     Digest validator, tool-access resolver, task consent
|   +-- contracts/    Interfaces (IMetricsPublisher, McpServerRuntime, IEventStore)
|   +-- security/     Rate limiting, input validation
|
+-- application/      Use cases and orchestration
|   +-- commands/     Command handlers (CQRS write side)
|   +-- queries/      Query handlers (CQRS read side)
|   +-- sagas/        Long-running processes (recovery; failover deprecated)
|   +-- event_handlers/ React to domain events
|   +-- services/     Application services (McpServerService, ValidatorPipeline, MutatorPipeline)
|   +-- ports/        Port interfaces (ObservabilityPort)
|
+-- infrastructure/   External concerns (implements domain contracts)
|   +-- discovery/    Docker, K8s, filesystem, entrypoint sources
|   +-- identity/     Identity middleware (tenant binding)
|   +-- persistence/  Repositories, Event Store (SQLite, PostgreSQL, in-memory)
|   +-- registry/     Registry client
|   +-- event_bus.py  In-process event bus
|   +-- command_bus.py CQRS command dispatcher
|   +-- query_bus.py  CQRS query dispatcher
|
+-- server/           Protocol and transport layer
    +-- api/          REST API (Starlette routes)
    |   +-- ws/       WebSocket endpoint (events)
    +-- tools/        MCP tool implementations + batch executor (the chokepoint)
    +-- bootstrap/    DI composition root
    +-- cli/          CLI (typer-based)
```

**Layer dependencies flow inward only:** Domain knows nothing about
infrastructure. Infrastructure implements domain contracts. Server depends on all
layers.

## System Architecture

```mermaid
flowchart TD
    rest["REST API (Starlette)<br/>/api/mcp_servers · /api/groups · /api/discovery · /api/ws/*"]
    mcp["MCP Protocol Layer<br/>FastMCP server (stdio or HTTP transport)<br/>hangar_* MCP tools · tools/call enforcement chokepoint"]
    cqrs["CQRS + Event Bus<br/>CommandBus → Handlers · QueryBus → Handlers · EventBus"]

    server["McpServer<br/>Aggregate"]
    group["McpServerGroup<br/>Aggregate"]
    sagas["Sagas"]

    infra["Infrastructure<br/>StdioClient · DockerLauncher · EventStore · HealthTracker<br/>Discovery Sources · Registry Client · Log Buffers"]

    rest --> mcp
    mcp --> cqrs
    cqrs --> server
    cqrs --> group
    cqrs --> sagas
    server --> infra
    group --> infra
```

## State Machine

```mermaid
stateDiagram-v2
    [*] --> COLD
    COLD --> INITIALIZING: start (ensure_ready)
    INITIALIZING --> READY: start succeeds
    INITIALIZING --> DEAD: start fails (start_failed)
    INITIALIZING --> DEGRADED: start fails at max_consecutive_failures
    READY --> DEGRADED: health checks fail max_consecutive_failures times
    READY --> DEAD: connection lost (crashed) or capability block
    READY --> COLD: stop or idle
    DEGRADED --> INITIALIZING: recovery saga restart
    DEGRADED --> DEAD: recovery saga gives up (given_up)
    DEAD --> INITIALIZING: deliberate start, or a call after the backoff
    INITIALIZING --> COLD: stop
    DEGRADED --> COLD: stop
    DEAD --> COLD: stop
```

**What moves a server:**

| From | To | When |
| ------ | ---- | ------ |
| COLD | INITIALIZING | A start: a call, `hangar_start`, `hangar_warm`, a group starting its members |
| INITIALIZING | READY | The start succeeded |
| INITIALIZING | DEAD | The start failed with fewer than `max_consecutive_failures` failures counted (`start_failed`), or the server exposed undeclared tools under capability enforcement `block` or `quarantine` (`capability_blocked`) |
| INITIALIZING | DEGRADED | The start failed and the count reached `max_consecutive_failures` |
| READY | DEGRADED | `max_consecutive_failures` health checks failed in a row |
| READY | DEAD | Its connection was found dead (`crashed`), or its catalogue gained an undeclared tool under `block` or `quarantine` (`capability_blocked`) |
| READY | COLD | Stopped, or reaped after `idle_ttl_s` |
| DEGRADED | INITIALIZING | The recovery saga restarts it |
| DEGRADED | DEAD | The recovery saga ran out of retries (`given_up`) |
| DEAD | INITIALIZING | A deliberate start, or a call naming it after its backoff (never a call for `capability_blocked`) |
| INITIALIZING, DEGRADED, DEAD | COLD | Stopped |

There is no direct DEGRADED -> READY transition: a degraded server is not health
checked, and only a restart (DEGRADED -> INITIALIZING -> READY) brings it back.
DEAD never goes straight to DEGRADED either; a start that fails again goes
DEAD -> INITIALIZING -> DEGRADED.

A server's call failures (timeouts, connection errors) count toward the same
`max_consecutive_failures` but do not move its state: a READY server whose calls
keep failing stays READY, and its calls are refused with `CircuitBreakerOpen`
until a health check passes (see [Circuit Breaker](#circuit-breaker)).

The aggregate's `VALID_TRANSITIONS` table lists fewer edges than this. A stop
assigns COLD directly from any state, and the two DEGRADED edges from
INITIALIZING and READY are assigned directly too, so a stop records
`McpServerStopped` and a degrade records `McpServerDegraded`, without a
`McpServerStateChanged` event.

## CQRS Pattern

Commands modify state, queries read state. They never mix.

- **Commands**: `StartMcpServerCommand`, `CreateMcpServerCommand`, `CreateGroupCommand`, `SetEgressPolicyCommand`, etc.
- **Queries**: `ListMcpServersQuery`, `GetMcpServerQuery`, `GetSystemMetricsQuery`, etc.
- **Events**: `McpServerStarted`, `ToolInvocationCompleted`, `HealthCheckFailed`, `DigestMismatchEvent`, etc.

All state changes emit domain events via `AggregateRoot._record_event()`. Events
are persisted to the Event Store for auditing and can be replayed. See
[Event Sourcing](EVENT_SOURCING.md).

## Threading

### Lock Hierarchy

Acquire in order to avoid deadlocks (see `lock_hierarchy.py`, in the shared kernel):

```
PROVIDER(10) < PROVIDER_GROUP(11) < EVENT_BUS(20) < REPOSITORY(31) < SAGA_MANAGER(40) < STDIO_CLIENT(50)
```

These are the levels a `TrackedLock` is created at: each server, each group,
the event bus, the in-memory server repository, the saga manager and each stdio
client. `lock_hierarchy.py` defines more levels (`COMMAND_BUS`, `EVENT_STORE`,
`HTTP_CLIENT` and others) that no tracked lock uses today, and some leaf locks,
such as the rate limiter's, are plain locks outside the hierarchy. `TrackedLock`
enforces the ordering at runtime while Python runs without `-O`, which the
published image does.

### Threads

| Thread | Purpose |
| -------- | --------- |
| Main | FastMCP server |
| Batch executor pool | Runs each call of a batch, gates included |
| Reader (per MCP server) | Read stdout, dispatch responses |
| Stderr Reader (per MCP server) | Capture stderr into log buffer |
| GC Worker | Idle MCP server cleanup |
| Health Worker | Periodic health checks |
| Metrics Snapshot Worker | Periodic metrics history capture |
| Group Recovery Worker | Starts this replica's group members again |

### Safe I/O Pattern

```python
# Copy reference under lock, I/O outside lock
with lock:
    if state == READY:
        client = conn.client
response = client.call(...)  # Outside lock
```

## Error Handling

| Category | Strategy |
| ---------- | ---------- |
| Transient (timeout, connection error) | Retried only under a configured `retry:` policy, or a `hangar_call` `max_attempts` above 1; otherwise one attempt. Counts against the server's consecutive failures |
| Permanent (tool not found) | Fail fast; the server's state is unchanged |
| MCP Server (app error) | Propagate, track metrics |

### Circuit Breaker

Two mechanisms carry the name.

- **A server's own breaker** is its health tracker: once its consecutive
  failures reach `max_consecutive_failures` the batch executor refuses calls to
  it with `CircuitBreakerOpen` (control #5), whatever its state. Failed calls
  raise the count without changing the state, so a READY server can be refused
  this way; the next passing health check resets the count. A DEAD server is
  judged by its backoff instead.
- **A group's circuit** opens after `circuit_breaker.failure_threshold` member
  failures (default 10) and marks the group degraded. Nothing on the call path
  asks it: calls keep going to members still in rotation, and are refused with
  `NoAvailableMemberError` only when none is left. It never half-opens on a
  timer; it closes once `min_healthy` members are back in rotation.

## Performance

**Recommended TTL:**

- Subprocess: 180-300s
- Container: 300-600s
- Remote: 600+ (connection pooling)
