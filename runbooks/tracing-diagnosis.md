# Runbook: tracing diagnosis

Use this page to find one request in your trace backend, read why Hangar allowed or refused it, and tell sampling apart from dropped spans and from export that never happened. It describes only behaviour that is shipped and proven by a test, except where a section says otherwise. Anything else is listed under [Not yet traced](#not-yet-traced).

How to configure the exporter, who owns the tracer provider, and how logs join traces are covered in [OpenTelemetry integrations](../observability/otel-integrations.md#effective-tracing-configuration).

The span trees and attribute values below were captured from a real `mcp-hangar serve --http` process, run from core `main` at `d9766bd4`. It exported over OTLP/gRPC to an OpenTelemetry Collector 0.96.0 with the file exporter from `examples/otel-collector/`. Retry examples come from the assertions of the core unit tests, not from a capture. The route and L7 examples were captured at the in-process OTLP receiver of core's T3 live tests `test_t3_route_decisions.py` and `test_t3_l7_verdicts.py`, run from core `main` at `f08ac564`. The `canary_fallback`, `no_available_member`, Audit-mode and evaluator-failure cases come from the assertions of the core unit tests. The warm, denied and failing call trees, the cold start, the health check spans and the audit records were checked again against a 2.24.0 gateway, at its console exporter and at an in-process OTLP receiver.

Attribute keys are the constants in core's `observability/conventions.py`, with two groups of exceptions. `error.type`, `exception.type` and the resource keys belong to OpenTelemetry. `hangar.startup.role`, `hangar.startup.mechanism`, `cold_start.result` and the audit record's `mcp.event.name` are exported as shown, but are defined next to the code that writes them rather than in that registry.

## Is anything being exported?

Check the gateway's startup log before you look in a backend. Each line below is logged once, at startup.

| Log event | Meaning |
| --- | --- |
| `tracing_initialized` with `exporters=['otlp_grpc']` | Hangar registered its own provider with that exporter. This does not prove delivery: nothing has contacted the collector yet. |
| `tracing_disabled_by_config` | `MCP_TRACING_ENABLED=false` or `observability.tracing.enabled: false`. No spans at all. |
| `tracing_disabled_otel_not_available` | The OpenTelemetry SDK is not installed. No spans at all. |
| `tracing_otlp_exporter_skipped` with `reason=empty_endpoint` | `OTEL_EXPORTER_OTLP_ENDPOINT` is set to an empty value. No OTLP exporter was added. |
| `tracing_otlp_exporter_unavailable` | `reason=unsupported_protocol` or `reason=package_missing`. No OTLP exporter was added. |
| `tracing_no_exporters_configured` | No exporter was added, so Hangar registered no provider. |
| `tracing_external_provider_in_use` | Another component registered a provider first. Hangar's spans go through that provider, and its exporter settings apply. |
| `tracing_sampler_configured` | The sampler class in use, for example `ParentBased`. |

## Find one request

A `hangar_call` over streamable HTTP produces one trace. This is the warm call from the capture:

```
tools/call hangar_call              SERVER, opened by the mcp SDK
  hangar_call
    hangar_call.validate
    hangar_call.authorize
    batch.execute
      batch.call.add                the call's governance span
        policy.check_access
        approval_gate.check
        concurrency.acquire
        command.send.InvokeToolCommand
          dispatch.InvokeToolCommand
            rate_limit.check
            handler.InvokeToolCommand
              execute_tool add      CLIENT, the upstream call
```

`event.publish.<Type>` and `event_store.append` spans also appear in the same trace. They are omitted here.

Ways to get to the trace:

- **From a log line.** Structured log lines written inside a span carry `trace_id` and `span_id`. The `batch_call_refused` line for a refused call is one of them.
- **From the caller's trace.** If the client sends a valid W3C `traceparent` in the request's `params._meta`, the SDK's SERVER span becomes a child of the caller's span, and the whole request sits in the caller's trace. Without a carrier, the SERVER span is the root of a new trace. Hangar's own propagation reads and writes `traceparent` and `tracestate` only, and it never forwards baggage upstream.
- **By server and tool.** `batch.call.<tool>` carries `mcp.server.id` and `gen_ai.tool.name`. For a call to a group, `mcp.server.id` is the group, and the member is `hangar.route.backend`. If the bound identity has them, it also carries `mcp.caller.type`, `mcp.caller.tenant_id` and `mcp.correlation_id`. The caller's identifiers (`mcp.caller.id`, `mcp.user.id`, `mcp.agent.id`, `mcp.session.id`) are added only when the operator opts in with `MCP_TRACING_CALLER_IDS=true` or `observability.tracing.caller_ids`; to find one caller's calls without it, use the audit records, which always carry the caller. Unknown values are left out, never exported empty.

Every span shares the resource of the process that emitted it, so `service.instance.id` picks out one replica.

The queries on this page run `jq` over the Collector's file exporter output: one OTLP JSON object per line. The attribute filters carry over to any backend. List the span names of one trace:

```bash
jq -r --arg t "$TRACE_ID" '.resourceSpans[]?.scopeSpans[].spans[]
  | select(.traceId == $t) | "\(.name) kind=\(.kind) status=\(.status.code // 0)"' telemetry.jsonl
```

## Go from a metric to an example trace

Since 2.41.0, three metrics carry a trace exemplar, so a latency spike or an error count can point at one real request:

| Metric | Exemplar on |
| --- | --- |
| `mcp_hangar_tool_call_duration_seconds` | The histogram bucket the call fell into. A failed call is not observed in this histogram. |
| `mcp_hangar_tool_calls_total` | The `success`, `error` or, since 2.42.1, `input_required` series of the server and tool. |
| `mcp_hangar_tool_call_errors_total` | The series of the call's `error_type`. |

The exemplar has two labels, `trace_id` and `span_id`. They are never metric labels, so they add no series.

**Turn it on.** Exemplars exist only in the OpenMetrics format, which `/metrics` serves when the scraper asks for it. The default `text/plain; version=0.0.4` response has none. Ask for it by hand first (add your credentials if `/metrics` requires them):

```bash
curl -s -H 'Accept: application/openmetrics-text; version=1.0.0' "$HANGAR_URL/metrics" \
  | grep 'mcp_hangar_tool_call_duration_seconds_bucket.* # {'
```

This line was captured from a gateway run from core `main` at `b123a278`:

```
mcp_hangar_tool_call_duration_seconds_bucket{le="0.0025",mcp_server="math",tool="add"} 1.0 # {span_id="4b7f530e164c5f9c",trace_id="ac9943a87378e51c934fffc15c798108"} 0.0010669231414794922 1798020150.816931
```

After `#` come the exemplar's labels, the observed value in seconds and the time of the observation. Prometheus keeps exemplars only when it runs with [`--enable-feature=exemplar-storage`](https://prometheus.io/docs/prometheus/latest/feature_flags/#exemplars-storage). No Hangar test covers the Prometheus side.

The scrape must also negotiate OpenMetrics. If you set `scrape_protocols`, keep `OpenMetricsText1.0.0` in the list.

**Follow it.**

1. Pick the slow bucket, or the `status="error"` series, for the server and tool.
2. Copy `trace_id` and open that trace, or pass it as `$TRACE_ID` to the query in [Find one request](#find-one-request).
3. Read the trace from its `batch.call.<tool>` span, then use [Diagnose a scenario](#diagnose-a-scenario). Do not expect `span_id` to be the call's own span: in the capture it was the `event.publish.ToolInvocationCompleted` span, where the metric is recorded.

**No exemplar?** Hangar adds one only when the observation is made inside a sampled span. With tracing off, or for an unsampled call, the sample is there without one. Each bucket and series keeps only its latest exemplar, so it is an example, not a list of the slow calls. An exemplar also does not prove that the trace was stored: the export can fail, and a Collector can drop the trace after Hangar sampled it. See [Sampling, dropped spans and missing export](#sampling-dropped-spans-and-missing-export).

## Diagnose a scenario

Start from what the caller saw. Each row names the attributes that settle it, all of them asserted by core's live tests at a real OTLP receiver.

| Symptom | Look at | It is this when |
| --- | --- | --- |
| First call slow, later calls fast | `mcp_server.cold_start`, `mcp_server.startup_wait` | [Cold start](#slow-first-call): one of the two spans takes most of the call. |
| Slow call that succeeds, or a failure after a delay | `invoke_with_retry` | [Retries](#slow-or-failed-after-retries): it has `hangar.retry.attempt` events. |
| Call blocked for seconds or minutes | `approval_gate.flow` | [Approval](#held-for-an-approval): the span is present and long. |
| Same call, different results | `hangar.route.backend` | [Backend selection](#answered-by-an-unexpected-backend): the member differs between the traces. |

### Slow first call

1. In the slow call's trace, look for `hangar.startup.role`. `leader` means this call performed the start, and `mcp_server.launch` sits under that span. `waiter`, on a `mcp_server.startup_wait` span, means it waited for a start that another call performed.
2. For a waiter, the duration of `mcp_server.startup_wait` is the time lost. The start itself is in another trace: follow the span's link to the leader's `mcp_server.cold_start`. The link is not a parent, so the two traces stay separate.
3. For the leader, compare `mcp_server.launch` with its siblings to see whether the process or the MCP handshake was slow. The tree is in [Cold start and waiting for a start](#cold-start-and-waiting-for-a-start).

Ten concurrent calls to one cold server give one `mcp_server.launch` and nine waits. More than one launch in such a burst means that the calls did not share a start.

### Slow or failed after retries

`hangar.retry.outcome` on `invoke_with_retry` says how the retries ended:

| `hangar.retry.outcome` | `hangar.call.outcome` | Reading |
| --- | --- | --- |
| `success` | `allow` | The caller got a result. For the caller, the retries show only as latency. |
| `exhausted` | `error` | Every attempt failed. The last failure has no `hangar.retry.attempt` event, because it was not retried. |

With `max_attempts: 3`, two failures and then a success give two events, with `hangar.retry.index` 1 and 2, and three `command.send.InvokeToolCommand` children, numbered 1 to 3. An exhausted call has two events as well. Read `hangar.retry.outcome`, not the number of events.

Add up `hangar.retry.backoff_s` to separate the time spent waiting from the time spent upstream. If the backoff is most of the call, tune the policy; if the attempts are, look at the server.

```bash
jq -c '.resourceSpans[]?.scopeSpans[].spans[] | select(.name == "invoke_with_retry")
  | {traceId, outcome: (.attributes[] | select(.key == "hangar.retry.outcome") | .value.stringValue),
     backoff_s: ([.events[]?.attributes[] | select(.key == "hangar.retry.backoff_s")
       | .value | (.doubleValue // .intValue) | tonumber] | add)}' telemetry.jsonl
```

### Held for an approval

A held call has an `approval_gate.flow` span that lasts as long as the hold. `approval.result` on it is the real outcome:

| `approval.result` | What happened | On `batch.call.<tool>` |
| --- | --- | --- |
| `granted` | An approver allowed the call. | `hangar.gate.decision` with `name=approval`, `outcome=allow`, `reason=approved` |
| `denied` | An approver refused it. | `hangar.call.outcome=deny`, `hangar.refusal.gate=approval` |
| `expired` | Nobody decided within `approval_timeout_seconds`. | The same as `denied` |
| `cancelled` | The caller gave up during the hold, so a late approval was refused. | Read this span: no test asserts the call span here |

- `denied` and `expired` look the same on the refusing gate, so read `approval.result` to tell a decision from a missing approver. Many `expired` holds point at approval delivery or at a window that is too short.
- Neither leaves an ERROR status: a refusal is UNSET, so an error filter does not find it. No cold start, retry or upstream span follows it.
- Read the key on `approval_gate.flow`. The surrounding `approval_gate.check` span uses `approval.result` too, with other values: `approved`, `approval_denied`, `approval_timeout`, `not_required`.
- A call still waiting has no `approval_gate.flow` or `batch.call.<tool>` span in the backend yet, because a span is exported when it ends. List pending holds with `GET /api/approvals`.

```bash
jq -c '.resourceSpans[]?.scopeSpans[].spans[] | select(.name == "approval_gate.flow")
  | {traceId, seconds: (((.endTimeUnixNano | tonumber) - (.startTimeUnixNano | tonumber)) / 1e9 | round),
     result: (.attributes[] | select(.key == "approval.result") | .value.stringValue)}' telemetry.jsonl
```

### Answered by an unexpected backend

1. Read `hangar.route.backend` on `batch.call.<tool>`: the member that served the call. `mcp.server.id` is the group and does not answer this question.
2. Read `hangar.route.reason` for why. The live tests cover `pinned`, `canary` and `load_balanced`; the full list is in [Which member served a group call](#which-member-served-a-group-call).
3. If a tenant you pinned reads `load_balanced`, check `mcp.caller.tenant_id` on the same span. The route is keyed on the authenticated tenant, so a missing or different value means that the pin was never matched.
4. If the trace was not stored, use the audit record: `tool_invocation` carries the group as `mcp.server.id` and the member as `hangar.route.backend`.

## Explain a decision

### Gate decisions

`batch.call.<tool>` gets one `hangar.gate.decision` span event for each stage of the batch executor's gate chain that runs. The events are recorded in order and none overwrites another. Each event carries `hangar.gate.name`, `hangar.gate.outcome` (`allow`, `deny`, `skip`, `deferred` or `error`), and, when the gate can say why, a bounded `hangar.gate.reason`. A digest-pin gate also records the pinned digest as `hangar.gate.revision`. The seventeen gate names are, in order: `cancelled_before_execution`, `global_timeout`, `resolve_target`, `tool_access`, `withdrawal`, `definition`, `digest_pin`, `header_exposure`, `circuit_breaker`, `validators`, `tenant_budget`, `approval`, `cold_start`, `deferred_definition`, `deferred_digest_pin`, `deferred_header_exposure` and `cancelled_after_cold_start`. `definition` and `deferred_definition` were added in 2.42.0, and `header_exposure` and `deferred_header_exposure` in 2.37.1; before 2.37.1 there were thirteen.

The call's summary is scalar: `hangar.call.outcome` is `allow`, `deny` or `error`. For a refusal, `hangar.refusal.gate` and `hangar.refusal.reason` name the first gate that refused. No gate, cold start or upstream span appears after it. This is the deny from the capture, a tool on the server's `deny_list`:

```
batch.call.power   status UNSET
  mcp.server.id=math  gen_ai.tool.name=power
  hangar.call.outcome=deny  hangar.refusal.gate=tool_access
  hangar.refusal.reason=tool_not_in_access_policy  error.type=ToolAccessDeniedError
  event hangar.gate.decision  name=tool_access  outcome=deny  reason=tool_not_in_access_policy
```

The trace stops at `policy.check_access`: there is no `concurrency.acquire`, no `command.send.InvokeToolCommand` and no `execute_tool` span. The gateway logged the refusal once, at warning, with the same trace ID:

```
batch_call_refused  gate=tool_access  reason=tool_not_in_access_policy
  error_type=ToolAccessDeniedError  mcp_server=math  tool=power  trace_id=... span_id=...
```

List every refused call and the gate that refused it:

```bash
jq -c '.resourceSpans[]?.scopeSpans[].spans[]
  | (.attributes // [] | map({(.key): (.value | to_entries[0].value)}) | add) as $a
  | select($a["hangar.call.outcome"] == "deny")
  | {traceId, name, gate: $a["hangar.refusal.gate"], reason: $a["hangar.refusal.reason"]}' telemetry.jsonl
```

### Refusal versus failure

Since 2.22.0, an expected refusal leaves the Hangar-owned spans UNSET. This covers a gate `deny`, an L7 deny or approval requirement raised at dispatch, and a command-bus rate limit. The refusing exception's class is still recorded as `error.type`. A failure ends ERROR with a bounded `error.type` and an `exception` event that carries only `exception.type`. The status never has a description, and no exception message or stack trace is exported. The core T3 live test asserts this for a tool that fails upstream: `batch.call.divide` is ERROR with `error.type=ToolInvocationError`, and the upstream's error text appears in no exported span.

Count errors on `batch.call.<tool>` or on the `execute_tool <tool>` CLIENT span, not on the SDK's SERVER span. On the flat-tool path, the mcp SDK sets its own SERVER span to ERROR for a `CallToolResult(isError=true)`, even when the call was a governance refusal. Hangar does not own that span and does not change it.

### Which member served a group call

Since 2.24.0, `batch.call.<tool>` carries `hangar.route.backend`, the server the call was dispatched to, and `hangar.route.reason`, why. `hangar.route.backend` is also on `mcp_server.cold_start` and on each `command.send.InvokeToolCommand`. The reasons are:

| `hangar.route.reason` | Meaning |
| --- | --- |
| `standalone` | The caller named a server directly, a group member included. No group selected anything, and `hangar.route.backend` equals `mcp.server.id`. |
| `load_balanced` | The group's load balancer picked the member. |
| `pinned` | The caller's tenant is pinned to the member by the group's canary policy. |
| `canary` | The tenant falls in the canary split. |
| `canary_fallback` | The pinned or canary member was out of rotation, so the load balancer picked another. The gateway also logs `canary_target_unavailable_fallback_lb`. |
| `no_available_member` | No member was in rotation. `hangar.route.backend` is absent, and the call is refused with `hangar.refusal.gate=resolve_target` and `hangar.refusal.reason=no_available_member`. |

Three tenants calling the same group, from the capture:

```
batch.call.whoami  mcp.server.id=llm-group  hangar.route.reason=pinned         hangar.route.backend=member-b
batch.call.whoami  mcp.server.id=llm-group  hangar.route.reason=canary         hangar.route.backend=member-b
batch.call.whoami  mcp.server.id=llm-group  hangar.route.reason=load_balanced  hangar.route.backend=member-a
  command.send.InvokeToolCommand  mcp.server.id=llm-group  hangar.route.backend=member-a
```

`mcp.server.id` means the logical target the caller named, for a group the group, on every span the executor opens for the call: `batch.call.<tool>`, `policy.check_access`, `approval_gate.check`, `concurrency.acquire`, `mcp_server.cold_start`, `invoke_with_retry` and `command.send.InvokeToolCommand`. The member a group selected is `hangar.route.backend`. This is since 2.24.0; in 2.23.0 and earlier, `mcp_server.cold_start` and `command.send.InvokeToolCommand` carried the member in `mcp.server.id`. The lifecycle spans `mcp_server.launch` and `mcp_server.startup_wait` are not opened by the call and still name the member they start.

To find the calls one member served, query `hangar.route.backend`, not `mcp.server.id`:

```bash
jq -c '.resourceSpans[]?.scopeSpans[].spans[]
  | (.attributes // [] | map({(.key): (.value | to_entries[0].value)}) | add) as $a
  | select(.name | startswith("batch.call.")) | select($a["hangar.route.backend"] == "member-a")
  | {traceId, name, target: $a["mcp.server.id"], reason: $a["hangar.route.reason"]}' telemetry.jsonl
```

### L7 egress verdicts

Since 2.24.0, when a server has an L7 egress policy, `batch.call.<tool>` carries the verdict of the call's last attempt:

- `hangar.l7.verdict`: `allow`, `audit_observed`, `deny`, `require_approval` or `approval_honored`.
- `hangar.l7.mode`: `audit` or `enforce`.
- `hangar.l7.rule_kind`: `tool`, `argument` or `header`. A verdict from the policy's default action reads `tool`.
- `hangar.l7.policy_id`: the policy's content hash, `sha256:` followed by hex digits. It is omitted when the id has another shape.

The policy's reasons, argument values and header names or values are never exported. Header rules apply to validated headers (ADR-025). An L7 verdict is not a gate: a `deny` or `require_approval` sets `hangar.call.outcome=deny`, keeps the spans UNSET and sets no `hangar.refusal.*`. This is the header deny from the capture:

```
batch.call.lookup   status UNSET
  mcp.server.id=region  hangar.route.reason=standalone  hangar.route.backend=region
  hangar.l7.verdict=deny  hangar.l7.mode=enforce  hangar.l7.rule_kind=header
  hangar.l7.policy_id=sha256:87783011bb11d9c9
  hangar.call.outcome=deny  error.type=EgressPolicyDeniedError
```

The refusal is logged at warning with bounded fields in place of `reason`:

```
batch_call_refused  error_type=EgressPolicyDeniedError  l7_verdict=deny  l7_mode=enforce
  l7_rule_kind=header  l7_inspection_failed=False  policy_id=sha256:87783011bb11d9c9
  mcp_server=region  tool=lookup  trace_id=... span_id=...
```

The policy's reasons are in the `egress_policy_enforced` warning and the `EgressPolicyEnforced` event, not on the span or the refusal line.

In Audit mode, a call the policy would have refused reads `hangar.l7.verdict=audit_observed` and `hangar.l7.mode=audit`, and nothing else about the call changes: `hangar.call.outcome=allow`, UNSET status, no `hangar.refusal.*` and no `batch_call_refused` line. The would-be action is in the `egress_policy_violation_observed` warning.

An evaluator failure is not a deny. When the policy refuses a call because it could not inspect the arguments, the span reads `hangar.l7.verdict=deny`, but `hangar.call.outcome` is `error` and, in Enforce mode, `batch.call.<tool>` ends ERROR. The log line is `batch_call_failed` at warning with `l7_inspection_failed=true`, not `batch_call_refused`. The spans inside the call stay UNSET, and the caller is refused as for any deny.

### Dispatch and rate limits

Every command and query dispatched on the buses gets a `dispatch.<Name>` span with `hangar.dispatch.operation`, and `hangar.dispatch.outcome` set to `success`, `rejected` or `error`. A command refused by the rate-limit middleware is `rejected`, and its `rate_limit.check` span stays UNSET. Rate limits are not gates and take no `hangar.gate.*` key.

### Cold start and waiting for a start

The first call to a cold server runs the start inside its own trace:

```
batch.call.add
  mcp_server.cold_start                 cold_start.result=success
    dispatch.StartMcpServerCommand
      rate_limit.check
      handler.StartMcpServerCommand     hangar.startup.role=leader
        mcp_server.launch               mcp.server.mode=subprocess
        initialize
        notifications/initialized
        tools/list
  concurrency.acquire
  command.send.InvokeToolCommand
  ...
```

In the capture, three calls reached a cold server concurrently. One trace has the shape above. The other two recorded `hangar.gate.decision name=cold_start outcome=skip reason=not_cold` and waited in a `mcp_server.startup_wait` span under `handler.InvokeToolCommand`, with `hangar.startup.role=waiter` and `hangar.startup.mechanism=ensure_ready`. A caller that waits in the executor's single flight instead records `hangar.startup.mechanism=single_flight`, and its wait span carries a link to the leader's `mcp_server.cold_start` when the leader published one. A waiter that arrives before that gets no link: Hangar never invents a cause. The launch span, `mcp_server.launch`, was added in 2.24.0.

The tree above is a subprocess server. Since 2.39.0 the start of a `remote` server first sends `server/discover`, which is a CLIENT span of its own like `initialize`. The shape below is read from the source at v2.39.0, not captured. A stateless (2026-07-28) upstream gets no `initialize` and no `notifications/initialized`:

```
      handler.StartMcpServerCommand     hangar.startup.role=leader
        mcp_server.launch               mcp.server.mode=remote
        server/discover
        tools/list
```

A `-32022` that offers 2026-07-28 adds a second `server/discover` span. An upstream that is not stateless shows `server/discover` followed by `initialize`, `notifications/initialized` and `tools/list`. A server declared `upstream_protocol: legacy` has no `server/discover` span, and its tree is the subprocess one with `mcp.server.mode=remote`.

```bash
jq -c '.resourceSpans[]?.scopeSpans[].spans[]
  | select(.name == "mcp_server.cold_start" or .name == "mcp_server.launch" or .name == "mcp_server.startup_wait")
  | {traceId, name, links: (.links // [] | length),
     attributes: (.attributes | map({(.key): (.value | to_entries[0].value)}) | add)}' telemetry.jsonl
```

### Retries

Two layers can retry one call, and both are recorded, since 2.22.0. Each `command.send.InvokeToolCommand` carries its 1-based `hangar.retry.index`. When a retry policy applies, the executor opens `invoke_with_retry` around the attempts. Each retried failure adds a `hangar.retry.attempt` event with `hangar.retry.layer=executor`, `hangar.retry.index`, a bounded `hangar.retry.reason` and `hangar.retry.backoff_s`. `invoke_with_retry` ends with `hangar.retry.outcome`: `success`, `exhausted` (the budget ran out) or `non_retryable` (the first failure was not worth retrying). The HTTP client's resends are `hangar.retry.attempt` events with `hangar.retry.layer=http` on the `execute_tool <tool>` CLIENT span. They are not separate CLIENT spans.

### Background work

These spans were added in 2.24.0. They are not children of a tool call:

- `mcp_server.health_check`: one span per check that runs, with `hangar.health.outcome` (`healthy`, `unhealthy` or `error`) and `mcp.health.consecutive_failures`.
- `saga.run`: one span per synchronous saga run, with `hangar.saga.type` and `hangar.saga.outcome`, and one `hangar.saga.step` event per step. A command fired later by a saga timer opens `saga.scheduled_command` in a new trace, linked to the span that scheduled it.
- `event.publish.<Type>`: one span per domain event, with `hangar.event.id`, `hangar.event.producer` and `hangar.event.delivery_mode` (`live`, `tailed` or `recovered`). Each handler run adds a `hangar.event.handled` event with its name, kind and outcome. `event_store.append` carries `hangar.event_store.append.outcome`.

### Payload shaping

Since 2.24.0. Request and response mutation each add a `hangar.shaping.mutation` event to `batch.call.<tool>`, with `hangar.shaping.direction` (`request` or `response`), `hangar.shaping.changed` and `hangar.shaping.duration_ms`. With no mutators registered, nothing is recorded. Batch truncation opens a `batch.truncate` span under `batch.execute` with `hangar.shaping.truncated_count` and `hangar.shaping.continuation`, and a batch with nothing cut opens none. A result over the size limit fails the call with `error.type=ResponseTooLarge`. Payloads and continuation ids are never recorded.

## Not yet traced

Do not build queries or alerts on these.

| Question | State |
| --- | --- |
| Whether a Collector's tail sampler kept or dropped a trace | Hangar emits no signal for it and no Hangar test covers it. Use the Collector's own metrics. |

## Sampling, dropped spans and missing export

These situations look the same in a backend, where the trace is absent. They have different causes and leave different evidence.

| Situation | Cause | Evidence |
| --- | --- | --- |
| **Not sampled** | The sampler decided not to record the trace. The default is `parentbased_always_on`, so a caller's `traceparent` with the sampled flag off turns Hangar's spans off for that request. | No counter moves and no log line is written. Check `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` and the caller's sampled flag. Audit records are still emitted for an unsampled call. |
| **Dropped at export** | The collector was unreachable or rejected the batch. The batch processor drops that batch. | `mcp_hangar_otlp_export_failures_total` increases, and the Helm chart's `MCPHangarTelemetryExportFailing` alert fires on it. Audit records have their own counter, `mcp_hangar_otlp_audit_export_failures_total`. |
| **Dropped at shutdown** | The final flush is bounded to five seconds. | `tracing_shutdown_timed_out` in the log. |
| **Dropped by tail sampling** | A Collector received the spans and its policy discarded the trace. | Nothing on the Hangar side. See [Route and tail-sample traces in a Collector](#route-and-tail-sample-traces-in-a-collector). |
| **Never exported** | Tracing is off, no exporter was built, or another provider owns export. | One of the startup lines in [Is anything being exported?](#is-anything-being-exported). The export-failure counter stays at zero, because nothing tries to export. |

Hangar has no counter for spans dropped because the SDK's in-memory batch queue was full. Tune that queue with the SDK's `OTEL_BSP_*` variables.

## Route and tail-sample traces in a Collector

No Hangar test covers this section. It follows the OpenTelemetry Collector's documentation for the [tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md) and the [load-balancing exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md), read in December 2026. Check the README of the version you run, and try the configuration on a test system first. The two examples pass `otelcol-contrib validate` in 0.167.0; no traffic was run through them.

**Tail sampling cannot recover what head sampling dropped.** Hangar's sampler decides first, and a span it does not record never reaches the Collector. To let the Collector choose, keep Hangar on the default `parentbased_always_on` and make sure that callers send the sampled flag. With a ratio sampler in front, a tail policy such as "keep every refusal" keeps only the refusals that the ratio let through.

**Send every span of a trace to the same Collector.** The processor decides from the spans one instance holds. Behind an ordinary load balancer, several replicas each see part of a trace and decide differently. Use two layers: the first receives OTLP and routes by trace ID with the load-balancing exporter, the second runs `tail_sampling`. The caller, every Hangar replica and any traced upstream must all export through the first layer. When the list of second-layer instances changes, some trace IDs move to another instance, so avoid scaling that layer while long holds are open.

**Make the decision wait cover the longest approval.** Spans that end before the hold, such as `hangar_call.authorize`, are exported at once and start the `decision_wait` timer. `approval_gate.flow`, `batch.call.<tool>` and the upstream call arrive only after the decision. Hangar's `approval_timeout_seconds` defaults to 300, and the processor's `decision_wait` to 30 seconds. At those values a long hold is judged before its outcome exists, and the spans that arrive later inherit that decision or are judged as if they were a new trace.

- Set `decision_wait` above the largest `approval_timeout_seconds` in use, plus the longest call and a margin for export delay.
- Raise `num_traces` to match. The processor must hold every trace for the whole wait, so it needs at least the rate of new traces multiplied by `decision_wait`: 100 traces per second for 360 seconds is 36,000. Beyond `num_traces`, the oldest traces are evicted undecided by default. Plan memory for it.
- Configure `decision_cache`, so that spans later than the wait follow the decision already made.
- `decision_wait_after_root_received` decides ordinary traces sooner. It is safe only when the root span ends last and arrives last. If the caller owns the root and gives up during a hold, its root arrives before Hangar's spans.

```yaml
# First layer: route by trace ID. Older Collector releases name this exporter `loadbalancing`.
exporters:
  load_balancing:
    routing_key: traceID
    protocol:
      otlp:
        tls:
          insecure: true  # plaintext, for a test system only
    resolver:
      dns:
        hostname: otelcol-tail-headless.observability.svc.cluster.local
```

```yaml
# Second layer: approval_timeout_seconds is 300 here.
processors:
  tail_sampling:
    decision_wait: 360s
    num_traces: 50000
    decision_cache:
      sampled_cache_size: 500000
      non_sampled_cache_size: 500000
    policies:
      - name: refused-or-failed
        type: string_attribute
        string_attribute: {key: hangar.call.outcome, values: [deny, error]}
      - name: errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: held-for-approval
        type: string_attribute
        string_attribute: {key: approval.result, values: [granted, denied, expired, cancelled]}
      - name: baseline
        type: probabilistic
        probabilistic: {sampling_percentage: 10}
```

Three consequences for reading Hangar's traces:

- A `status_code` policy alone loses the refusals, because Hangar leaves them UNSET. Select them by `hangar.call.outcome`.
- Each trace is decided on its own. A kept `mcp_server.startup_wait` can link to a leader's trace that was dropped, and an exemplar can name a dropped trace.
- Tail sampling applies to traces only. Audit records are logs: keep them in a logs pipeline without sampling, and use them for calls whose trace was dropped.

## Missing audit records

An OTLP audit record (scope `mcp_hangar.audit`, `mcp.event.name=tool_invocation`) is written for an invoked tool, with `mcp.tool.status` `success`, `error` or, since 2.42.1, `input_required` when the upstream asked for input. Since 2.24.0, a call that a gate or an L7 policy refused gets one too, with `mcp.tool.status=denied` and `hangar.gate.name` and `hangar.gate.reason` (or the `hangar.l7.*` fields). A gate that broke and an L7 evaluator failure write none. If records are missing:

- Check that audit export is on. It needs an OTLP endpoint set explicitly, in `OTEL_EXPORTER_OTLP_ENDPOINT` or `observability.tracing.otlp_endpoint`. `MCP_AUDIT_EXPORT_ENABLED=false` turns it off.
- Check `mcp_hangar_otlp_audit_export_failures_total` and the `audit_log_export_initialized` log line.
- Compare the allowed calls with the audit records that arrived:

```bash
jq -c '.resourceLogs[]?.scopeLogs[] | select(.scope.name == "mcp_hangar.audit") | .logRecords[]
  | {traceId, attributes: (.attributes | map({(.key): (.value | to_entries[0].value)}) | add)}
  | select(.attributes["mcp.event.name"] == "tool_invocation")' telemetry.jsonl
```

## Live-install checklist

Run through this list on a new install before relying on its traces.

1. **Image and versions.** Record the image digest (`kubectl get pod -o jsonpath='{.status.containerStatuses[*].imageID}'`). The image installs the OpenTelemetry packages unpinned at build time, so read the versions in the running container (`pip show opentelemetry-sdk opentelemetry-exporter-otlp`). Every exported span's resource also carries `telemetry.sdk.version`.
2. **Effective settings.** Read the startup lines `tracing_sampler_configured`, `tracing_otlp_exporter_added` (protocol, and whether the endpoint came from Hangar's configuration or from the environment and SDK default) and `tracing_initialized` (the exporters). Hangar does not log endpoints or headers, so compare the environment with the [precedence rules](../observability/otel-integrations.md#effective-tracing-configuration).
3. **Export health.** Check that `mcp_hangar_otlp_export_failures_total` and `mcp_hangar_otlp_audit_export_failures_total` stay flat. Enable the chart's alerts and dashboards (`prometheusRule.enabled`, `dashboards.enabled`) from [mcp-hangar/helm-charts](https://github.com/mcp-hangar/helm-charts/tree/main/mcp-hangar/files) instead of writing your own.
4. **Collector self-telemetry.** Confirm that the Collector's own metrics (port 8888 in the example) show spans and log records being accepted, not refused.
5. **Controlled requests.** Make one warm call and one call to a tool you have denied. Check that the warm trace ends in an `execute_tool <tool>` CLIENT span, that the denied call has `hangar.call.outcome=deny` with no CLIENT span, and that one `tool_invocation` audit record arrived for each: `mcp.tool.status=success` for the warm call and `denied` for the denied one.
