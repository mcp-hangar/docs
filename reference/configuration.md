# Configuration Reference

All MCP Hangar behavior is controlled through a YAML configuration file and environment variables. Every command finds the config file by one rule, highest first: a path on the command line (the command's own flag, then the global `--config`), then `$MCP_CONFIG`, then `./config.yaml` if the working directory has one, then `~/.config/mcp-hangar/config.yaml`, the file `init` writes -- see [CLI: which file a command reads](cli.md#default-locations). Where a setting has both an environment variable and a YAML key, which one wins depends on the setting: most environment variables win, but the top-level `rate_limit` block wins over `MCP_RATE_LIMIT_*`, and `logging.level` wins over an `MCP_LOG_LEVEL` of `INFO`. Each section below says which applies.

## `mcp_servers`

MCP Server definitions. Each key is a unique MCP server ID.

```yaml
mcp_servers:
  math:
    mode: subprocess
    command: [python, -m, math_server]
    idle_ttl_s: 300
    health_check_interval_s: 60

  my-api:
    mode: remote
    endpoint: https://api.example.com/mcp
    idle_ttl_s: 600

  my-container:
    mode: docker
    image: my-mcp:latest
    volumes:
      - ./data:/data:ro
    resources:
      memory: "512m"
      cpu: "1.0"
```

| Key | Type | Default | Range | Description |
| ----- | ------ | --------- | ------- | ------------- |
| `mode` | `str` | `"subprocess"` | subprocess, docker, container, remote, group | MCP Server mode. `container` is an alias of `docker`. `podman` is not a mode and refuses the config; select Podman with `MCP_CONTAINER_RUNTIME`. `group` is described under [`groups`](#groups). |
| `command` | `list[str]` | -- | -- | Command for subprocess mode (required for subprocess). Its first element's base name must be on the executable allow-list -- `bun`, `deno`, `docker`, `node`, `npx`, `podman`, `python`, `python3`, `python3.11` to `python3.14`, `uv`, `uvx` -- or the launch is refused. `MCP_ALLOWED_COMMANDS` replaces the list |
| `image` | `str` | -- | -- | Docker image for docker mode (required for docker) |
| `endpoint` | `str` | -- | -- | HTTP endpoint for remote mode (required for remote) |
| `env` | `dict[str, str]` | `{}` | -- | Environment variables passed to the MCP server process |
| `idle_ttl_s` | `int` | `300` | 1--86400 | Seconds of inactivity before the MCP server is auto-stopped |
| `health_check_interval_s` | `int` | `60` | 5--3600 | Interval between health checks in seconds |
| `max_consecutive_failures` | `int` | `3` | 1--100 | Consecutive health check failures before marking degraded |
| `volumes` | `list[str]` | `[]` | -- | Docker volume mounts (docker mode only) |
| `build` | `dict` | -- | -- | Docker build configuration (docker mode only) |
| `resources` | `dict` | `{memory: "512m", cpu: "1.0"}` | -- | Container resource limits (docker mode only) |
| `network` / `network_mode` | `str` | `"none"` | -- | Container network mode (docker mode only) |
| `read_only` | `bool` | `true` | -- | Read-only filesystem (docker mode only) |
| `user` | `str` | -- | -- | Container user. `"current"` maps to host `uid:gid` |
| `args` | `list[str]` | -- | -- | Container CMD override (docker mode only). A subprocess server does not read it; put its arguments in `command` |
| `description` | `str` | -- | -- | Human-readable MCP server description |
| `tools` | `list` or `dict` | -- | -- | Predefined tool schemas (list) or access policy (dict). See below. |
| `auth` | `dict` | -- | -- | HTTP auth configuration (remote mode only) |
| `tls` | `dict` | -- | -- | TLS for a `remote` upstream: `verify_ssl` (bool, default `true`) and `ca_cert_path` (a bundle to trust, for an upstream signed by your own CA). Both are honoured from 2.5.0; earlier releases accepted and discarded them. Since 2.32.0 also `peer_identity` (`key_ref` and a `spki_sha256` key list: the server is pinned by its key, needs an `https://` endpoint, refuses `verify_ssl: false` and ignores `ca_cert_path`) and `max_connection_age`. See [Key-pinned upstreams](../guides/KEY_PINNED_UPSTREAMS.md) |
| `http` | `dict` | -- | -- | HTTP transport configuration (remote mode only) |
| `upstream_protocol` | `str` | `"auto"` | auto, legacy | Since 2.39.0, how Hangar opens a `remote` upstream. `auto` probes `server/discover` and speaks the 2026-07-28 stateless lifecycle to an upstream that serves it, falling back to `initialize` otherwise; `legacy` never probes and always runs the `initialize` handshake. Remote mode only: the key on a `subprocess`, `docker` or `container` server, or any other value, refuses the configuration at load; a `group` does not read it. Read from the configuration file only; the REST API and the operator cannot set it. Changing it rebuilds the server on reload. See [Protocol versions and sessions](../guides/HTTP_TRANSPORT.md#protocol-versions-and-sessions) |
| `max_concurrency` | `int` | -- | >= 0 | Per-MCP server concurrency limit; `0` means no limit. Unset uses `execution.default_mcp_server_concurrency` |
| `max_response_bytes` | `int` | -- | > 0 | Largest upstream response this server's transport reads before failing the call with `ResponseTooLarge`. Wins over `execution.max_response_bytes` and `MCP_MAX_RESPONSE_BYTES`. Anything but a positive integer refuses the config |
| `capabilities` | `dict` | -- | -- | Declared capability contract (network, filesystem, environment, tools, resources, `enforcement_mode`). Hangar enforces these at runtime and flags deviations. |
| `access` | `dict` | -- | -- | Prompt and resource access policy. See [Prompts and resources](#prompts-and-resources-access) |
| `tool_access` | `dict` | -- | -- | `tool_access.member.<tenant>`: a per-tenant policy for this server, with the same keys as `tools` plus `access` |
| `tool_projection` | `dict` | -- | -- | Digest pins, and the tools a front door serves (`flat`, required there since 2.37.0). See [Digest Pinning](#digest-pinning) and [What a front door serves](#what-a-front-door-serves-tool_projectionflat) |
| `header_exposure` | `dict` | -- | -- | See [Header Exposure](#header-exposure) |

`network_mode` and `user` are in the key check since 2.28.0; before, each
logged `unknown_config_key` and strict mode refused it. Write `network` rather
than `network_mode`.

### `mode: remote` and the SSRF policy

A `remote` upstream **declared here is not covered by the SSRF policy**, and the
difference from registering one through the REST API is deliberate.

`POST /api/mcp_servers` validates the endpoint before accepting it -- an address
in a private range, or a cloud metadata host, is answered `400 ssrf_blocked` --
and marks the upstream so that every later connection re-resolves the hostname
and refuses an address the policy rejects. That second check is what closes DNS
rebinding: a name that resolved to a public address when it was registered, and
is later re-pointed at an internal one, is refused on the next connection rather
than followed.

An upstream declared in `config.yaml` gets neither check. The file is trusted
input written by the operator, and a gateway sitting in the same cluster as its
backends usually means the private address it wrote there; refusing it would
break working deployments to enforce a rule about a channel the operator already
controls. From 2.6.0 the gateway logs one line per such upstream at startup
(`ssrf_policy_not_applied_to_config_file_endpoint`), naming the server, its
endpoint and what does not apply to it. Nothing is refused.

If you want an endpoint checked, register it through the REST API instead of the
file. The reasoning is recorded in
[ADR-021](../adr/ADR-021-config-file-endpoints-outside-the-ssrf-policy.md).

From 2.27.0, [`ssrf.trusted_networks`](#ssrf) lets the API register an endpoint
in a private network the deployment names, such as a Kubernetes Service range.

### `tools` dual format

The `tools` key accepts two formats depending on intent.

**List format** -- predefined tool schemas. The MCP server is not started to discover tools; schemas are served directly.

```yaml
mcp_servers:
  static-math:
    mode: subprocess
    command: [python, -m, math_server]
    tools:
      - name: add
        description: Add two numbers
        inputSchema:
          type: object
          properties:
            a: { type: number }
            b: { type: number }
```

**Dict format** -- tool access policy using fnmatch glob patterns, matched
against the bare tool name as the upstream reports it.

```yaml
mcp_servers:
  restricted:
    mode: subprocess
    command: [python, -m, full_server]
    tools:
      allow_list:
        - "safe_*"
        - "read_*"
      deny_list:
        - "internal_*"
```

When `allow_list` is set, only matching tools are exposed. When only `deny_list` is set, all tools except matches are exposed.

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `allow_list` | `list[str]` | `[]` | Glob patterns; when set, **only** matching tools are exposed and `deny_list` is ignored |
| `deny_list` | `list[str]` | `[]` | Glob patterns; matching tools are hidden. Wins over `approval_list` |
| `approval_list` | `list[str]` | `[]` | Glob patterns; matching tools stay visible but each call is **held for a human decision** before it runs |
| `approval_timeout_seconds` | `int` | `300` | How long a held call waits for a decision. Must be a positive integer |
| `approval_channel` | `str` | *(unset)* | Which delivery channel notifies for approvals this policy holds. Unset means the deployment's `approvals.channel`. Approvals are routed on it |

The same block is accepted at every scope that takes an access policy — an
`mcp_servers` entry, a `groups` entry, a group member, and the per-tenant
`tool_access.member` block — and all four go through one parser, so a key cannot
be honoured at one scope and dropped at another.

**An invalid policy refuses the configuration** *(2.25.0)*. A `tools:` policy at
any of those scopes, or an `access:` block, with one invalid field fails the
boot, and a reload is refused with the previous policy kept in force. The
`ConfigurationError` names the scope and the field:

```text
Invalid tools access policy for mcp_server 'calc': Invalid deny_list: expected a list of patterns, got str 'add'
```

Invalid means an `approval_timeout_seconds` that is not a positive integer, an
empty or non-string pattern, a whitespace-only `approval_channel`, or an
`allow_list`, `deny_list` or `approval_list` that is not a list, or a policy block
that is present but is not a mapping -- `tools: add`, a null `tools:`, or the
same at `access:`, `tool_access:` or a `tool_access.member` entry (on a server,
`tools:` may still be a list of tool schemas, each a mapping). Write a single
pattern as `deny_list: [add]`. Before 2.25.0 an invalid field logged
`invalid_tools_access_config` (or its group, member, tenant or `access`
variant) and the gateway booted with **no policy** for that scope, so denied
tools ran and approval-listed tools ran without a hold; and a string list was
split into its characters, so `deny_list: add` denied `a` and `d` and allowed
`add` ([mcp-hangar#1648](https://github.com/mcp-hangar/mcp-hangar/issues/1648),
[mcp-hangar#1718](https://github.com/mcp-hangar/mcp-hangar/issues/1718)). A
policy you mean to have no effect is removed by deleting the block.

### What a front door serves (`tool_projection.flat`)

*Since 2.37.0.* Three keys on an `mcp_servers` entry take tool names, and each
answers a different question. None of them is read from another.

| Key | Question it answers | Effect of a name it lists |
| --- | --- | --- |
| `tools:` as a list | Which tools does this server have? (visibility) | The tool exists, with the schema written there; a name it does not list does not exist |
| `tools:` as a mapping | Which tools may be called? (access policy) | `allow_list`, `deny_list` and `approval_list` decide whether a call runs, for every caller |
| `tool_projection.flat` | Which tools does a front door serve under their own names? (flattening) | The tool is in a front door's `tools/list` and callable by its own name there |
| `tool_projection.pins` | Is this still the tool that was reviewed? (contract) | A tool whose digest moved is withheld, under `digest_enforcement: block` |

Listing a tool in `flat` does not allow it: a tenant's policy still decides,
and a tool a policy denies stays unlisted. `flat` is not an access policy
either. It chooses a front door's surface and nothing else, but on a front door
a tool it does not list cannot be called by any path.

```yaml
mcp_servers:
  payments:
    mode: remote
    endpoint: http://payments:8080/mcp
    tools:
      deny_list: [delete_account]
    tool_projection:
      flat: [charge, refund]            # served under their own names
  search-pool:
    mode: group
    members:
      - id: search-1
        mode: remote
        endpoint: http://search-1:8080/mcp
    tool_projection:
      flat: [search]                    # the group's list covers its members
  audit-log:
    mode: remote
    endpoint: http://audit:8080/mcp
    tool_projection:
      flat: []                          # serves its resources, no tool
tool_access:
  mode: front_door
```

The rules, all checked when the configuration loads:

- With `tool_access.mode: front_door`, every top-level `mcp_servers` entry,
  servers and groups alike, must set `tool_projection.flat`. An entry without it
  refuses to start, and the message says the surface must be chosen:

  ```text
  mcp_servers.payments is served on a front door (tool_access.mode: front_door) and has not chosen which of its tools are projected under their own names. That surface must be chosen explicitly: add tool_projection.flat to 'payments' with the tools to project, or flat: [] for none. There is no `flat: all`. ...
  ```

- `flat` is a list of tool names. There is no `flat: all` and no wildcard: a
  name containing `*`, `?`, `[` or `]`, or the name `all`, is refused.
- A name the entry's own `tools:` does not make visible is refused: one a
  `tools:` list does not declare, or one a `tools:` policy does not allow. The
  message names both keys. A per-tenant `tool_access.member` policy is not
  consulted here; it narrows the list per caller at request time.
- Under `egress`, which serves no tool under its own name, `flat` is refused
  (ADR-027).
- A reload of a file that drops the key, or adds an entry without it, is
  refused before anything stops, and the gateway keeps serving what it served.

What a tool that is not listed becomes on a front door:

- It is not in `tools/list`, and a call of it answers `-32601`, as a name that
  does not exist does.
- No other path reaches it: `hangar_call` is not served on a front door. Until
  discovery on demand ships
  ([mcp-hangar#1373](https://github.com/mcp-hangar/mcp-hangar/issues/1373)),
  name every tool a client must call.

What `flat` does not change:

- A member of one group is projected by its group's list, not by its own.
- `flat` does not narrow prompts, resources or subscriptions. An entry with
  `flat: []` still serves them on a front door, which still serves only callers
  with a tenant.
- A task follow-up (`tasks/get`, `tasks/result` and the others) is governed by
  the tool-access policy, not by `flat`.
- Who may call a projected tool: `tool:invoke` from the authorizer, narrowed by
  tool-access policy (ADR-028).

A server registered over `POST /api/mcp_servers` or by a discovery source,
including every server the Kubernetes operator registers, has no
configuration entry, so it cannot declare `flat`. A front door projects none
of its tools. Declare a server in `config.yaml` to serve its tools on a front
door, or serve it from an `egress` gateway.

To fill the list, read the tool names from the server. `mcp-hangar pin` prints
every tool each server serves, and on a front door it needs the key already
present, so write `flat: []` first. `pin --write` writes `pins`, never `flat`:
copy the names you want served into `flat` yourself. `mcp-hangar init` and the
client import write `flat` with the tools their smoke test saw.
[`mcp-hangar add`](cli.md#add) writes no `flat` key. `mcp-hangar config check`
reports a missing or refused `flat` without starting anything.

**Why there is no default.** Before 2.37.0 a front door served every tool of
every upstream under its own name, so an upstream that gained a tool put it in
front of every tenant no policy excluded, at the next listing, without anyone
choosing it. Each entry now names its surface, and an upgraded front door
refuses to start rather than keep the old surface without a word. The cost falls
on deployments whose clients do need every tool of a server: they list each one
by name and keep the list up to date when the upstream adds a tool. It also
falls on servers registered over REST or by discovery, which a front door does
not serve at all. If most of your fleet arrives that way, an `egress` gateway is
the closer fit until discovery on demand ships.

### Prompts and resources (`access`)

`tools:` governs tools. The sibling `access:` block governs the other two kinds
with the same parser, the same value object and the same resolver — only the
kind the policy is keyed under differs:

```yaml
mcp_servers:
  docs_server:
    mode: remote
    endpoint: https://docs.example.com/mcp
    access:
      prompt:
        deny_list: ["draft_*"]
      resource:
        allow_list: ["docs://*"]
```

A resource is matched by its **upstream** URI (`docs://guide/1`), not the
`hangar://<upstream>/…` form the gateway projects — the upstream form is the
stable identity, and the owning server is already the policy scope.

Enforcement lands at both ends of every surface: `prompts/list` + `prompts/get`,
`resources/list` + `resources/templates/list` + `resources/read`, and the
handed-out `resource_link` catalogue. A denied item is absent from the listing
**and** refused on fetch, with the refusal indistinguishable from the one a
nonexistent item gets. An undefined block leaves that kind unrestricted, the
same rule an undefined `tools:` block has always followed.

`approval_list` is **not** accepted here, and a config carrying it is refused at
load. The approval gate runs on tool calls and nowhere else; a hold on a fetch is
decided against in
[ADR-024](../adr/ADR-024-approval-hold-belongs-on-a-tool-call.md). Use
`deny_list` to withhold a prompt or a resource. Before 2.13.1 the key parsed,
registered, and enforced nothing while the startup check refused the boot over it
([#1042](https://github.com/mcp-hangar/mcp-hangar/issues/1042)).

### Holding a tool for a human (`approval_list`)

`approval_list` marks tools as visible but gated: the caller's `tools/call` is
held, an approval record is created and notified through this policy's channel,
and the call runs only if a human approves it inside
`approval_timeout_seconds`. A denial or an expiry refuses the call — the gate
fails closed.

```yaml
mcp_servers:
  payments:
    mode: remote
    endpoint: https://payments.example.com/mcp
    tools:
      deny_list:
        - "internal_*"
      approval_list:
        - "refund_*"
        - "issue_credit"
      approval_timeout_seconds: 600
      approval_channel: slack       # optional; defaults to approvals.channel
```

With that config, `list_transactions` runs straight through, `internal_reconcile`
is not exposed at all, and `refund_payment` is held for up to ten minutes while
someone decides. `deny_list` wins over `approval_list`: a tool matched by both is
hidden, not gated.

Pending approvals are listed and resolved over the REST API
(`GET /api/approvals`, `POST /api/approvals/{id}/resolve`) — see
[REST API](rest-api.md). Resolution requires the `approval:resolve` permission.

Notification is a separate concern from resolution. `event_stream` and `noop`
ship in core; any other channel resolves from the
`mcp_hangar.approvals.delivery` entry-point group. Each approval is delivered
through the channel its policy names, so two servers can notify different
places. See [Approval delivery adapters](../guides/APPROVAL_ADAPTERS.md).

> **Before 2.1.0 this key did nothing.** `approval_list` existed on the internal
> policy object but no config parser read it, so a `tools:` block naming it
> parsed as *no access policy at all* and the matching tools ran ungated
> ([#678](https://github.com/mcp-hangar/mcp-hangar/issues/678)). If you have such
> a block, it becomes live on upgrade — see
> [Upgrade to 2.1.0](../upgrade.md#upgrade-to-210).

### Notification channels (`approvals`)

```yaml
approvals:
  enabled: true            # the gate itself; on by default, inert until a policy gates a tool
  channel: event_stream    # the deployment default, used by any policy that names none
  delivery:
    required: false        # refuse to boot if a gated policy's channel notifies nobody
  stdio_wait_seconds: 50   # on stdio, the longest an approval stays open
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Turn the gate off entirely. See the interaction with [`startup_checks`](#startup_checks) below |
| `channel` | `str` | `event_stream` | Channel for any policy that does not name one |
| `delivery.required` | `bool` | `false` | When `true`, a gated policy whose channel reaches nobody **refuses the boot** instead of logging at `ERROR` |
| `stdio_wait_seconds` | `int` | `50` | Since 2.36.0. On a gateway serving stdio, an approval stays open for the shorter of this and `approval_timeout_seconds`. A value that is not a positive integer logs `approval_stdio_wait_invalid` and falls back to 50. HTTP is unaffected |
| `<channel>` | `map` | -- | Settings for an installed delivery adapter, keyed by its channel name and passed to it as-is. Since 2.28.0 the key check accepts the block the configured `channel` names, beside `slack` and `webhook`; a block for any other name logs `unknown_config_key` |

`dashboard` is an old name for `event_stream`; it still resolves, and logs
`approval_delivery_channel_renamed`.

`stdio_wait_seconds` exists because a stdio client gives up on a request after
its own timeout (60 seconds by default in the MCP TypeScript SDK), and a held
call it has abandoned should not be granted. When the limit ends the window the
approval moves to `expired`, an approve that arrives later is refused, and a
retried call opens a new approval. Raise it if your client waits longer; lower
it if your client gives up sooner.

Since 2.39.1 the approval window is the only limit on a hold: a policy's
`approval_timeout_seconds`, and over stdio the shorter of that and
`stdio_wait_seconds`. The time a call is held does not count against a `hangar_call` `timeout`, the front door's 30 s
call budget or the facade's `timeout_s`
([mcp-hangar#2271](https://github.com/mcp-hangar/mcp-hangar/issues/2271)).
Before, the call budget ended the hold first, so on a front door the effective
window was 30 s whatever the window said. Over HTTP no wait limit applies, and a
client that times out or disconnects does not cancel the held call: an approval
given after it has gone still runs the tool, and the result reaches nobody. Keep
`approval_timeout_seconds` below the request timeout of the clients you serve.

`event_stream` is the built-in channel: it does not push anywhere itself,
because the notification already travels as a `ToolApprovalRequested` domain
event on `/api/ws/events`, which any client holding `audit:read` can stream. A
channel that has to reach somewhere else — Slack, a pager, a ticket queue — is
an installed adapter.

`noop` reaches nobody by design. Choosing it, or naming a channel no installed
package claims, leaves the gate **armed and unmanned**: held calls wait out
`approval_timeout_seconds` and then deny, which looks exactly like a broken
gateway from the client side. That is why the startup check reports it, and why
`delivery.required` exists for deployments that would rather not start at all.

> **Before 2.7.0 `approval_channel` was a label.** It was recorded on the
> approval and merged across scopes, but one global delivery handled every
> approval whichever policy raised it. A config setting different channels per
> server silently got one. Those configurations now route as written — check
> them before upgrading if you relied on the old behaviour.

Note the interaction with [`startup_checks`](#startup_checks): disabling the gate
while a policy still names `approval_list` makes the server **refuse to boot**,
rather than start and execute those calls ungated.

## `ui_resources`

MCP Apps (SEP-1865) lets an upstream hand back a `ui://` resource that a client
renders in a webview — an execution and exfiltration surface, so Hangar gates it
separately from ordinary resources and **denies every `ui://` resource by
default**.

```yaml
ui_resources:
  tenants:
    "tenant:a":
      allowlist:
        - "ui://reports/"          # trailing "/" grants a path prefix
        - "ui://dash/q3"           # exact URI
        - "ui://widgets/*"         # explicit wildcard
      csp: "default-src 'none'; script-src 'self'"   # optional
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `tenants.<id>.allowlist` | `list[str]` | `[]` | `ui://` URIs, path prefixes (trailing `/`) or wildcards (trailing `*`) this tenant may be served. Empty denies everything |
| `tenants.<id>.csp` | `str` | *(restrictive default)* | Content-Security-Policy attached to an allowed `ui://` resource |

Two independent gates have to pass before delivery, and both fail closed:

1. **The allowlist.** A tenant with no entry — and a caller carrying no tenant —
   keeps the empty allowlist, so the resource is absent from `resources/list` and
   `resources/read` answers the way it does for a URI that does not exist. An
   unparseable entry is skipped with a warning, which leaves that tenant denied.
2. **Consent.** An allowlisted `ui://` resource is still held for a human
   decision on `resources/read`, delivered and resolved exactly like a tool
   approval. Consent cannot be switched off from the file: SEP-1865 mandates it,
   and it is the one hold that belongs on a fetch
   ([ADR-024](../adr/ADR-024-approval-hold-belongs-on-a-tool-call.md)). A
   deployment with no approval gate wired therefore cannot deliver a `ui://`
   resource at all.

Listing does not ask for consent — only delivery does, so a `resources/list`
carrying ten allowlisted `ui://` entries raises no prompts.

Before 2.13.1 neither half was reachable: no configuration built a policy and no
consent gate was attached, so `ui://` was denied whatever the config said
([#1048](https://github.com/mcp-hangar/mcp-hangar/issues/1048)).

## `startup_checks`

At the end of bootstrap — the funnel `serve`, `serve --http` and the facade all
pass through — Hangar checks that every subsystem the configuration *demands* is
actually reachable on the path this process took. The question asked per
subsystem is: the config demands it, and is the runtime object that serves it
present?

```yaml
startup_checks:
  enforce: true
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enforce` | `bool` | `true` | When `false`, a fail-closed subsystem that is unreachable logs at `ERROR` instead of refusing the boot |

Two outcomes:

- **Refuses the boot** — a security subsystem the config demands is absent. The
  only one today is the approval gate: a tool on `approval_list` with no gate
  service raises a configuration error reading `Configured subsystem is not
  reachable on this server: approval_gate required by tools.approval_list on
  <scope>`. A gateway that cannot hold a call is a gateway executing it
  unapproved, so starting anyway would be failing open.
- **Logs at `ERROR`** — everything else, e.g. the governed task relay enabled by
  `relay_tasks_enabled` with no governed task store, or a gated policy whose
  notification channel reaches nobody (`approval_delivery`). The event is
  `subsystem_configured_but_unreachable`, carrying `subsystem`, `required_by` and
  `fail_closed`.

`approval_delivery` is the one check that starts in the second group and can be
moved to the first. The gate it belongs to is already fail-closed — a held call
that nobody decides expires and is denied — so a missing *notification* is a
missing signal, not missing enforcement, and refusing the boot over it would
trade a degraded notify path for an outage. Set
[`approvals.delivery.required: true`](#notification-channels-approvals) to make
it refuse anyway.

Setting `enforce: false` downgrades the refusals to error logs. There is
deliberately no switch that makes an unreachable subsystem silent.

The approval-gate policies are read off the tool-access resolver rather than the
raw YAML, so a policy introduced by hot reload or over REST is measured the same
way as one from the config file.

## Digest Pinning

Digest pinning validates tool schemas against precomputed SHA-256 digests. Since
v1.3.0, digests are computed from RFC 8785 JSON Canonicalization Scheme (JCS)
output. Recompute existing pins after upgrading from versions that used
`json.dumps` canonicalization.

Unknown-tool handling uses `DigestUnknownPolicy` values (`block`, `warn`,
`allow_unverified`):

- `block` -- reject tools that do not have a known pinned digest.
- `warn` -- allow unknown tools and emit a warning.
- `allow_unverified` -- allow tools without a verified digest.

Mismatch handling (when a tool's schema does not match its pinned digest) uses
the separate `DigestEnforcement` levels (`audit`, `warn`, `block`):

- `audit` -- allow the mismatched tool and record the event for audit.
- `warn` -- allow the mismatched tool and emit a warning.
- `block` -- reject tools whose schema does not match the pinned digest.

`allow_degraded` was renamed to `allow_unverified` in v1.3.0. The old string is
still accepted with a `DeprecationWarning` in v1.4.0, but new configuration
should use only `allow_unverified`.

A single digest also normalizes `None`, `{}`, `[]`, and `""` as absent values.
Tool entries with a missing, empty, or non-string `name` field are rejected.

*Since 2.44.0* a pin can be three digests instead of one, and `mcp-hangar pin`
and `init` write that form ([ADR-033](../adr/ADR-033-a-pin-tells-a-structural-change-from-a-description-change.md)):

```yaml
mcp_servers:
  demo:
    mode: subprocess
    command: [python, server.py]
    tool_projection:
      pins:
        echo:
          structure: 5a7c572d942884dc60ffffcd8ed79774f785a89a0005cc9bfb569bac5a4213d8    # name, inputSchema, outputSchema
          description: 154d65d3a5b2b5e71b01b1e62a7417b232c56cc2261e14bd1cdd4b8861ac43ac
          annotations: 44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a  # this one: no annotations
```

A difference in any of the three is a mismatch. Under `block`, a tool is served
with its `annotations` when every blocking pin on it has three digests; a
single-digest pin does not cover them, so they are stripped. A release before
2.44.0 cannot read the mapping and withholds the tool under `block`: upgrade
every replica first, and put the single digests back before a rollback. A
single-digest pin keeps working; [`pin --upgrade`](cli.md#convert-single-digest-pins)
converts those that still hold.

Since v1.4.0, digest pins are enforced on the live invocation path. Since v2.6.0
they can be declared for every caller as well as per tenant:

```yaml
mcp_servers:
  payments:
    mode: remote
    endpoint: https://payments.example.com/mcp
    tool_projection:
      digest_enforcement: block
      pins:                                  # every caller, including an anonymous one
        refund: 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
      tenant_overrides:
        "tenant:a":
          pins:                              # this tenant only; wins over the block above
            refund: fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `tool_projection.digest_enforcement` | `str` | `block` | Per-MCP server mismatch handling: `audit`, `warn`, or `block` |
| `tool_projection.description_changes` | `str` | `refuse` | `refuse` or `record` (2.44.0+). With `record`, `block` serves a tool with a three-digest pin after a plain description change, and records each mismatch. Under `tenant_overrides.<tenant>` only `refuse` has an effect. Another value refuses the configuration. See [Classes of a change](#classes-of-a-change) |
| `tool_projection.pins` | `dict[str, str \| dict]` | `{}` | Tool name to its pin, applied to every caller: a 64-character lowercase SHA-256 digest, or a mapping of `structure`, `description` and `annotations` (2.44.0+) |
| `tool_projection.tenant_overrides.<tenant>.pins` | `dict[str, str \| dict]` | `{}` | The same, for one tenant; takes precedence over `tool_projection.pins` |
| `tool_projection.upstream` | `str` | -- | The upstream identity the pins were taken from, as `mcp-hangar pin --write` writes it (2.28.0+). The pins hold only while the server points at that upstream; a different one is a mismatch whatever its tools say. *Since 2.44.0* under `block` such a tool is left out of the listings too, not only refused at the call |
| `tool_projection.new_tools` | `str` | `allow` | `withhold` or `allow` (2.28.0+). With `withhold`, on a scope that has pins, a tool the pins do not admit is withheld and a call of it is refused as withdrawn. A server with no pins has no baseline and withholds nothing. See below |
| `tool_projection.withdrawn` | `list[str]` | `[]` | Tools withdrawn for every caller. Also accepted under `tenant_overrides.<tenant>`, for that tenant only. *Since 2.43.0* `mcp-hangar pin --write` and `init` add a tool [flagged at its first pin](cli.md#a-tool-flagged-at-its-first-pin); remove the name, and keep the pin, to serve it |
| `tool_projection.withdrawn_prompts` | `list[str]` | `[]` | Prompts withdrawn, the same way |
| `tool_projection.withdrawn_resources` | `list[str]` | `[]` | Resources withdrawn, named by their upstream uri, the same way |
| `tool_projection.flat` | `list[str]` | -- | The tools a front door serves under their own names (2.37.0+). Required on every entry with `tool_access.mode: front_door`, refused under `egress`. See [What a front door serves](#what-a-front-door-serves-tool_projectionflat) |

Every key here is also accepted on a group's `tool_projection`.

**Pin values.** A pin is the tool's 64-character hex SHA-256, or a mapping of
three. A mapping with a missing, extra or malformed member is unreadable. *Since 2.34.2*
uppercase hex and the `sha256:<hex>` spelling are read as the digest they name.
Any other value is logged at ERROR as `invalid_config_digest_pin` and holds its
tool as drifted: under `digest_enforcement: block` the tool is withheld until
the pin is corrected (for example with `mcp-hangar pin --write`); under `audit`
or `warn` it reports drift on every re-check until fixed. Under
`new_tools: withhold` such a pin admits nothing, and a server whose only pins are
unreadable still has a baseline, so every other tool it serves is withheld too.
A pin written in uppercase or as `sha256:<hex>` that used to be ignored now
enforces, so a stale one withholds its tool under `block`; `mcp-hangar pin
--check` shows it. `pins`,
`tenant_overrides` and each `tenant_overrides.<tenant>` must be mappings; a list
or a string there refuses the configuration at boot, on reload and in
`mcp-hangar config check`. An empty key (`pins:` with nothing under it) pins
nothing. Before 2.34.2 an unreadable pin, and a block of the wrong shape, were
skipped without a word, leaving the tool unpinned.

**`new_tools: withhold`.** The listings a model reads omit a tool the pins do
not admit, and a call of it is refused with `ToolWithdrawnError` -- *since
2.34.2* also on a cold server, before the server is started, and for a tool name
the upstream does not serve at all. One `ToolAdmissionRequested` event names a
tool waiting to be pinned when it appears in the server's catalogue; for a call
refused on a cold server it is published only once something else starts the
server. The REST tool routes show such a tool as its name and digests with
`withheld: "withdrawn"` ([REST reference](rest-api.md#get-mcp-server-tools)).
Since 2.34.2 `new_tools: withhold` beside pins declared on a group withholds
too, whether the call names the group or a member.

**A definition that does not validate.** *Since 2.42.0* a tool whose upstream
definition does not encode as UTF-8 JSON, validate as an MCP `Tool` or hash to
a digest is withheld whatever this block says: in every `digest_enforcement`
mode, pinned or not, and also for a malformed field a `block` pin strips before
serving. A call of it is refused with `ToolDefinitionInvalidError`, gate reason
`definition_invalid`. A `tool_definition_withheld` warning names the server,
the tool and the error type once per change, never the definition text. No key
here brings the tool back; fix the definition at the upstream. `mcp-hangar pin
--write` skips only that tool and keeps any pin it already has. See
[Front-Door Mode](../guides/FRONT_DOOR.md#a-tool-whose-definition-does-not-validate)
and the [2.42.0 upgrade note](../upgrade.md#a-tool-whose-definition-does-not-validate-is-withheld-including-fields-a-pin-does-not-serve).

Pins are independent per MCP server, and resolution is narrowest first: a pin
declared for the calling tenant wins over one declared for all tenants.

**A per-tenant pin needs authentication.** The tenant id reaches the enforcement
path from the authenticated principal and from nowhere else, so on a gateway
with `auth.enabled: false` every caller is anonymous, carries no tenant, and
matches no per-tenant pin -- drift stays computable and nothing stops it. Since
v2.6.0 that configuration **refuses to start**, naming the pins it found and the
auth setting that makes them unmatchable. Use `tool_projection.pins` to pin
without authentication; it holds every caller, including an anonymous one.

### Classes of a change

*Since 2.44.0* a tool that differs from its three-digest pin gets one class, the
first of these that applies:

| Class | What changed |
| --- | --- |
| `upstream` | The server points at another upstream than the pin names |
| `structural` | A schema, an annotation that now makes the tool look safer (`readOnlyHint: true`, say), or an annotation whose effect is not known. Also any annotation when the approved ones are not available |
| `description_cue` | The description or `annotations.title`, with a new cue: text that reads like an instruction to the agent, a path or URL, a reference to other tools, or a request to conceal. Also when the approved text is not available or a text is longer than 16 KiB |
| `description_plain` | The description or title with no new cue, or an annotation that does not make the tool look safer |

The screen is a heuristic: `description_plain` does not say that a change is
harmless. The class changes what `block` does only with
`description_changes: record`, which serves `description_plain` and refuses the
rest. The strictest scope wins when a group and its member both have a pin. A
served change is not approved: the next one is compared with the same pin.

The approved text comes from the pin ledger in the event store, recorded the
first time a replica serves a definition that matches the pin. Without a durable
event store it is lost at a restart, and until the tool is served unchanged
again every description change is `description_cue`.

The class is in `DigestMismatchEvent.change`, with the reason and the digests of
both sides, and `refused` says whether the change was refused.
[`mcp-hangar why`](cli.md#why) shows them, and the call's span carries
`hangar.pin.change_class`. The answer to the client names neither. A
single-digest or unreadable pin gets no class, except `upstream` for a single
digest whose server moved.

### Re-checking pins against the upstream

*Since 2.25.0* every READY server that a pin covers -- a `pins` or
`tenant_overrides.<tenant>.pins` entry on the server, or on a group it is a
member of -- is re-listed on an interval, set by a **top-level** key, not the
per-server block above
([mcp-hangar#1693](https://github.com/mcp-hangar/mcp-hangar/issues/1693)):

```yaml
tool_projection:
  pin_recheck_interval_s: 60   # the default; 0 turns the re-check off
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `tool_projection.pin_recheck_interval_s` | `int` | `60` | Seconds between re-listings of pinned servers. `0` turns it off; any other value must be 5--3600, and anything else, a string or a boolean included, refuses the boot. Read at start: a reload does not change it |

A pinned tool the upstream changed without sending `tools/list_changed` is
refused (`ToolDigestMismatchError`, gate reason `digest_mismatch`) from the
next call after the pass that sees it -- at most one interval, plus the time
the pass takes to list the pinned servers, after the change. The pass logs
`tool_digest_pin_drift_detected` at warning and publishes one
`DigestMismatchEvent` when it first sees the drift, *since 2.44.0* also for a pin
that names another upstream. Each pass sends one
`tools/list` per pinned server to its upstream, from every replica. Servers
that are `cold`, starting, degraded or DEAD are not listed and not started;
a listing that fails keeps the previous catalogue. A re-list refreshes the rest
of the catalogue too, so a tool added without an announcement is seen within an
interval, and a pinned server whose `capabilities` enforcement blocks or
quarantines a tool outside `expected_tools` is blocked at its next call.

Since 2.39.0 a `remote` upstream that serves the 2026-07-28 stateless
lifecycle has no channel to send `tools/list_changed` on, so for such a server
a change is caught by this re-check or at the server's next start. See
[Protocol versions and sessions](../guides/HTTP_TRANSPORT.md#protocol-versions-and-sessions).

Before 2.25.0 the catalogue a pin was checked against was refreshed only at
start and on `tools/list_changed`, so an unannounced change was served under
the old pin until the gateway restarted.

## Header Exposure

SEP-2243 lets a tool annotate an `inputSchema` property with `x-mcp-header`; a
conforming client then sends that argument's value as an HTTP header. The spec's
only defence against annotating a secret is a SHOULD NOT, so an upstream that
annotates `api_key` obliges every client to put the key in front of every
intermediary on the path.

Since v2.14.0, `header_exposure` sits beside `tool_projection` on an MCP server
or a group and says which parameter names you are willing to have exposed that
way:

```yaml
mcp_servers:
  payments:
    mode: remote
    endpoint: https://payments.example.com/mcp
    header_exposure:
      deny_annotated: ["*token*", "*secret*", "*password*", "api_key", "*_key"]
      on_violation: withdraw          # warn (default) | withdraw | refuse_boot
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `header_exposure.deny_annotated` | `list[str]` | `[]` | Globs matched case-insensitively against both the `x-mcp-header` token and the property path |
| `header_exposure.on_violation` | `str` | `warn` | `warn`, `withdraw`, or `refuse_boot`. Any other value is rejected at parse |

`warn` serves the tool and logs; `withdraw` withholds it from `tools/list` and
answers `-32601` on the call; `refuse_boot` refuses to serve the catalogue at
all. The default is `warn`, so adding the block does not change what a client
sees until you choose otherwise.

Since 2.37.1, `withdraw` and `refuse_boot` also refuse the tool on
`hangar_call`, with `ToolHeaderWithheldError`. The `header_exposure` gate
refuses it with reason `header_exposure_withdraw`, `header_exposure_refuse_boot`
or, for an invalid annotation, `invalid_x_mcp_header`. A tool whose schema is
not in the catalogue until its cold start is judged by the
`deferred_header_exposure` gate after it, and refused as `schema_unknown` if a
block that withholds governs the server and the schema is still missing.
`warn` adds no refusal of its own; an invalid annotation is refused whatever
the block says.

Since 2.38.0, Hangar sends the `Mcp-Param-*` headers a tool annotates when it
calls a `remote` upstream, so the same verdict governs what Hangar itself puts
in a header. Under `warn`, or with no block, an annotated argument's value is
sent in a header, unless the annotations are invalid. Under `withdraw` or `refuse_boot` the HTTP client refuses the
call before sending anything (`ParamHeaderRefusedError`), even on a path that
skipped the gates.

An unknown `on_violation` **refuses the configuration** rather than falling back
to the default -- the same contract as an unknown `arguments.secretPatterns`
group in an egress policy, and for the same reason: a control that reports as
enforcing while its action never fires is worse than one that is off.

The block is a config overlay, so deleting it and reloading restores whatever it
withheld. A group member inherits the block declared on its group.

Independently of any configuration, a tool whose `x-mcp-header` annotations are
*syntactically* invalid is withheld from the front-door projection since v2.14.0
-- a conforming client drops it on arrival, so advertising it handed out a tool
nobody could call. Both controls are counted by
`mcp_hangar_projection_withdrawals_total{reason}`.

See the [front-door guide](../guides/FRONT_DOOR.md#header-exposure-x-mcp-header)
for the full behaviour, including why the projected schema is never edited and
which headers Hangar refuses to mirror.

## `headers`

What Hangar does with an `Mcp-Param-*` value it could not check against the
request body. The `mcp` SDK validates that agreement before dispatch and is
**fail-open by design**: when the called tool's schema cannot be resolved, the
check is skipped and the call is dispatched anyway.

Since v2.14.0 an `MCPEgressPolicy` can select on those headers, so this is no
longer somebody else's problem. **Independently of any configuration**, a header
selector does not match a request whose validation was skipped -- it falls
through to the tool rules and the policy default. This section is the opt-in
control above that: refuse the call outright instead of serving it.

```yaml
headers:
  param_validation:
    required: true      # default: false
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `headers.param_validation.required` | `bool` | `false` | Refuse a `tools/call` whose `Mcp-Param-*` headers could not be validated, with `HEADER_MISMATCH` (`-32020`), instead of serving it. A non-boolean refuses to start |

The block is global rather than per-server: the condition is a failed listing on
*this request*, not a property of the upstream the call would reach, so it does
not belong beside the per-server `header_exposure` block even though the two
govern the same SEP.

Turning it on converts an upstream availability problem into a client-visible
refusal for every call carrying header parameters, whether or not a policy
selects on them -- which is why it is opt-in while the non-match is not. Skips
are counted by `mcp_hangar_param_header_validation_skipped_total{reason}`.

See [ADR-025](../adr/ADR-025-header-selectors-must-not-match-unvalidated-headers.md)
and the [front-door guide](../guides/FRONT_DOOR.md).

## `execution`

System-wide concurrency limits.

```yaml
execution:
  max_concurrency: 50
  default_mcp_server_concurrency: 10
```

| Key | Type | Default | Range | Description |
| ----- | ------ | --------- | ------- | ------------- |
| `max_concurrency` | `int` | `50` | 0 = unlimited | System-wide maximum concurrent tool invocations |
| `default_mcp_server_concurrency` | `int` | `10` | 0 = unlimited | Default per-MCP server concurrency limit |
| `max_response_bytes` | `int` | `33554432` (32 MiB) | > 0 | Largest upstream response either transport reads before failing the call with `ResponseTooLarge`, for every server without its own `max_response_bytes`. `MCP_MAX_RESPONSE_BYTES` wins over it |
| `tenant_limits` | `dict[str, dict]` | -- | -- | Per-tenant execution budgets, keyed by tenant id (see below) |

A negative limit, or a `max_response_bytes` that is not a positive integer,
refuses the config. *Since 2.44.0* every problem in `execution`, `resource_links`
and `http` is reported at once, each with its path, such as
`execution.tenant_limits.tenant:a.rps`. A limit written in quotes, as a fraction
or as a boolean is still read, logs `invalid_config_value`, and is refused by
`HANGAR_CONFIG_STRICT=1`, by `mcp-hangar config check` and from 3.0.0.

### `tenant_limits`

```yaml
execution:
  tenant_limits:
    "tenant:a":
      max_concurrency: 5
      rps: 2
      burst: 10
    "*":
      max_concurrency: 2
      rps: 1
      burst: 5
```

Each entry needs exactly `max_concurrency` (integer, at least 1), `rps` (a
number above 0) and `burst` (integer, at least 1); a missing or extra key
refuses the config. A listed tenant gets its own budget. `"*"` is a template:
every unlisted tenant gets a budget of its own built from it, and callers with
no tenant share one. With no `"*"` entry, an unlisted tenant and a caller with
no tenant are refused. A call over its budget is refused at once with
`TenantQuotaExceeded`, never queued. Budgets are counted per replica.

## `discovery`

Auto-discovery of MCP servers from external sources.

```yaml
discovery:
  enabled: true
  refresh_interval_s: 60
  auto_register: false
  sources:
    - type: docker
      mode: additive
    - type: filesystem
      mode: additive
      path: /etc/mcp/mcp_servers
      watch: true
```

| Key | Type | Default | Range | Description |
| ----- | ------ | --------- | ------- | ------------- |
| `enabled` | `bool` | `false` | -- | Enable or disable discovery |
| `refresh_interval_s` | `int` | `30` | -- | Interval between discovery scans in seconds |
| `auto_register` | `bool` | `true` | -- | Automatically register discovered MCP servers |
| `sources` | `list[dict]` | `[]` | -- | Discovery source configurations (see below) |
| `security` | `dict` | -- | -- | Security constraints for discovery |
| `lifecycle` | `dict` | -- | -- | Lifecycle management for discovered MCP servers. In the key check since 2.28.0; before, it logged `unknown_config_key` and strict mode refused it |

### `sources[]` entry

Only `type` and `mode` are read by Hangar itself. Every other key is passed to
that source's factory untouched — which is what lets a third-party source be
configured here without core knowing its option names.

`type: kubernetes` needs the Kubernetes Python client, which is an extra:
`pip install mcp-hangar[kubernetes]`. The published image ships it. Without it
Hangar starts, logs `discovery_source_unavailable`, and this source discovers
nothing.

| Key | Type | Description |
| ----- | ------ | ------------- |
| `type` | `str` | Source type: `kubernetes`, `docker`, `filesystem`, `entrypoint`, or any type registered under the `mcp_hangar.discovery_sources` entry point group. An unregistered type **fails startup** |
| `mode` | `str` | `additive` (only adds, the default) or `authoritative` (adds and removes). Any other value **fails startup**. *Since 2.34.2* an authoritative source removes a server it stopped reporting once the server's TTL has passed since it was last seen. A source whose scan fails, or that cannot reach what it watches, removes nothing that cycle. *Since 2.34.4* neither does a scan that fails in part: a Kubernetes namespace whose pod listing fails while the API answers, or a discovery file that exists but cannot be parsed or loaded, keeps what it registered and logs `discovery_part_failed_servers_kept` every cycle. A deleted file, a disabled definition and a file the trust checks refuse still remove their server after its TTL. See [Discovery Modes](../guides/DISCOVERY.md#discovery-modes) |
| `path` | `str` | Directory to scan (filesystem source), default `/etc/mcp-hangar/mcp_servers.d/`; a relative path is taken from the working directory |
| `pattern` | `str` | File glob inside `path` (filesystem source), default `*.yaml` |
| `watch` | `bool` | Enable file watching (filesystem source), default `true` |
| `socket_path` | `str` | Docker/Podman socket (docker source) |
| `allowed_mount_paths` | `list[str]` | Docker source, *since 2.34.2*: absolute host directories a container's `mcp.hangar.volumes` label may mount from. A label is honoured only when every host path in it is absolute and under one of these; `/` and any `*.sock` file are refused even there, and `~` is not expanded. A container whose label names anything else is not registered, and is logged once as `docker_discovery_label_volumes_refused`. Default empty: every container carrying the label is refused |
| `namespaces` | `list[str]` | Kubernetes namespaces to scan |
| `label_selector` | `str` | Kubernetes label selector |
| `in_cluster` | `bool` | Use in-cluster Kubernetes config, default `true` |
| `allow_local_modes` | `bool` | Kubernetes source, *since 2.34.2*: let a pod's `mcp-hangar.io/mode` annotation ask for a mode other than `http` (the default), `sse` or `remote` -- such as `subprocess`, which runs a command on Hangar's own host. Default `false`: such a pod is skipped and logged once as `kubernetes_discovery_local_mode_refused`. Only the boolean `true` opens it; a string such as `"yes"` does not |
| `allowed_namespaces` | `list[str]` | Kubernetes namespace allowlist; empty means "everything not denied" |
| `denied_namespaces` | `list[str]` | Kubernetes namespace denylist, default `[kube-system, default]`. Wins over the allowlist |
| `group` | `str` | Python entry point group to read servers from (entrypoint source), default `mcp.mcp_servers` |

A container discovered by the docker source runs with a read-only root
filesystem since 2.34.2, as a declared one does; the label
`mcp.hangar.read-only: "false"` opts it out. For every container server,
discovered or declared, a mount whose host path is `/` or normalises to it is
refused.

The filesystem source skips a definition file, and logs
`filesystem_discovery_file_refused` once with the reason, when the file
resolves through a symlink to a path outside `path`, is not a regular file, or
(on POSIX) is world-writable or sits under a world-writable directory between
it and `path` -- a sticky directory such as `/tmp` included. A world-writable
mode on a read-only mount is not refused, so a Kubernetes ConfigMap or Secret
volume keeps working; a writable `emptyDir` root (0777) is refused. Nothing
turns these checks off (2.34.2+).

### `security` sub-section

Constraints applied to every source, whatever it discovers.

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `allowed_namespaces` | `list[str]` | -- | **Deprecated** — moved to the kubernetes source entry above. Still honoured, and logs `discovery_namespace_policy_deprecated_location`; the source's own setting wins when both are present |
| `denied_namespaces` | `list[str]` | -- | **Deprecated** — see `allowed_namespaces` |
| `require_health_check` | `bool` | `true` | Require health check before registration |
| `require_mcp_schema` | `bool` | `false` | Require valid MCP schema |
| `max_mcp_servers_per_source` | `int` | `100` | Maximum MCP servers per source |
| `max_registration_rate` | `int` | `10` | Registrations per minute |
| `health_check_timeout_s` | `float` | `5.0` | Health check timeout in seconds |
| `quarantine_on_failure` | `bool` | `true` | Quarantine MCP servers that fail health checks |

### `lifecycle` sub-section

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `default_ttl_s` | `int` | `90` | Default TTL for discovered MCP servers |
| `check_interval_s` | `int` | `10` | Lifecycle check interval in seconds |
| `drain_timeout_s` | `int` | `30` | Drain timeout before removal |

## `retry`

Retry policy for failed tool invocations.

**Scope: `hangar_call`.** The policy is consulted by the batch executor behind
that tool, which serves a single call and a batch alike. It governs nothing
else: discovery, health checks and the HTTP transport have their own settings
(see the `http` block's `max_retries` for the transport-level one).

The tool argument `max_attempts` can **lower** the attempt count for a single
call but never raise it above what is configured here: the operator decides how
hard this gateway leans on an upstream. With no `retry` block at all, a call is
attempted once unless the caller asks for more.

Refusals are never retried, whatever `retry_on` says -- access and egress
denials, approval-required holds, authentication and authorization failures,
rate limits and validation errors. Retrying a decision asks the same question
again, and re-driving an approval gate holds a human decision open once per
attempt.

*Consulted since 2.17.1; before that the block was parsed and logged but no
code read it back.*

```yaml
retry:
  default_policy:
    max_attempts: 3
    backoff: exponential
    initial_delay: 1.0
    max_delay: 30.0
    retry_on:
      - ConnectionError
      - TimeoutError
  per_mcp_server:
    sqlite:
      max_attempts: 5
    fetch:
      max_attempts: 2
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `default_policy.max_attempts` | `int` | `3` | Maximum retry attempts |
| `default_policy.backoff` | `str` | `exponential` | Backoff strategy: `exponential`, `linear`, or `constant` |
| `default_policy.initial_delay` | `float` | `1.0` | Initial delay in seconds |
| `default_policy.max_delay` | `float` | `30.0` | Maximum delay in seconds |
| `default_policy.retry_on` | `list[str]` | transient errors | Exception type names to retry on. Unset means `MalformedJSON`, `JSONDecodeError`, `Timeout`, `TimeoutError`, `ConnectionError`, `McpServerNotResponding`, `TransientError`, `McpServerProtocolError` and `NetworkError` |
| `default_policy.jitter` | `bool` | `true` | Add random jitter to each delay |
| `default_policy.jitter_factor` | `float` | `0.25` | Jitter range as a fraction of the delay (`0.25` = ±25%) |
| `per_mcp_server` | `dict[str, dict]` | `{}` | Per-server overrides keyed by MCP server ID; each value takes the same keys as `default_policy` and is **merged over it** (unset keys inherit the default) |

## `truncation`

Batch-response truncation with continuation IDs. **Opt-in.** When enabled,
[`hangar_call`](tools.md#hangar_call) batch responses that exceed the size
budget are truncated; each truncated result carries a `continuation_id`, and the full
payload is held in a cache for
[`hangar_fetch_continuation`](tools.md#hangar_fetch_continuation) /
[`hangar_delete_continuation`](tools.md#hangar_delete_continuation) to retrieve
or drop. A truncated result only advertises a `continuation_id` when the full
payload was actually stored -- a cache write that fails yields a truncated
result with no continuation rather than an ID that cannot be fetched.

```yaml
truncation:
  enabled: true
  max_batch_size_bytes: 900000
  min_per_response_bytes: 10000
  cache_ttl_s: 300
  cache_driver: memory        # or: redis
  # redis_url: redis://redis:6379/0   # required when cache_driver: redis
  max_cache_entries: 10000
  preserve_json_structure: true
  truncate_on_line_boundary: true
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `false` | Enable truncation (opt-in) |
| `max_batch_size_bytes` | `int` | `900000` | Maximum total batch response size in bytes |
| `min_per_response_bytes` | `int` | `10000` | Minimum bytes allocated to each response in a batch; must not exceed `max_batch_size_bytes` |
| `cache_ttl_s` | `int` | `300` | TTL for cached full responses, in seconds |
| `cache_driver` | `str` | `memory` | Continuation cache backend: `memory` or `redis` |
| `redis_url` | `str` | -- | Redis connection URL; **required** when `cache_driver: redis` |
| `max_cache_entries` | `int` | `10000` | Maximum entries held by the `memory` cache |
| `preserve_json_structure` | `bool` | `true` | Truncate JSON payloads without breaking JSON validity |
| `truncate_on_line_boundary` | `bool` | `true` | Truncate text payloads at line boundaries |

### Choosing the cache driver

**`memory` is per-replica.** A continuation minted on one replica is only
fetchable on the replica that truncated the response. On a single instance that
is correct and needs no Redis. On a coordinated deployment (a `coordination:`
block) it is legal but almost certainly wrong -- Hangar logs
`truncation_memory_cache_is_per_replica` at boot to say so. See
[Running more than one replica](../cookbook/25-multiple-replicas.md).

**`redis` is shared, and it fails closed.** When the operator asked for Redis,
Hangar **refuses to boot** if Redis is unusable: the `redis` package missing, a
bad `redis_url`, or a server that cannot serve a `SETEX` (the boot probe is a
real `SETEX` round trip, not a `PING`, so a Sentinel listen port cannot pass
for a working store). There is no silent fallback to the in-memory cache; the
boot log names the backend actually in use. Install the client with the
`[redis]` extra (`pip install mcp-hangar[redis]`) -- the published container
image already ships it.

## `interceptors`

Opt-in built-in validators that gate every `tools/call` on the invoke path.
**Off by default:** an absent or empty section registers no validators. Each
entry names a built-in validator `type`; the remaining keys are passed to that
validator. A spec naming an unknown `type`, or missing `type` entirely,
**refuses startup** rather than silently skipping the guard.

```yaml
interceptors:
  validators:
    - type: payload_size
      max_bytes: 1000000
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `validators` | `list[dict]` | `[]` | Validator specs, registered in source order; each is a dict with a `type` key plus per-type parameters |
| `validators[].type` | `str` | required | Built-in validator name; the only one today is `payload_size` |

### `payload_size` validator

Denies a `tools/call` whose JSON-encoded payload exceeds a byte cap, guarding
upstream servers from oversized arguments. **Fail-closed:** a payload that
cannot be serialized for measurement is denied too.

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `max_bytes` | `int` | `1000000` | Maximum JSON-encoded payload size in bytes; larger requests are denied |

## `hot_loading`

Registry-backed on-demand loading: [`hangar_load`](tools.md#hangar_load)
resolves a server from an MCP registry, installs its package (uvx/npx) and
starts it at runtime; [`hangar_unload`](tools.md#hangar_unload) reverses it.
**Enabled by default**; `enabled: false` switches the capability off entirely.
Requires `httpx`; without it hot loading is unavailable and Hangar logs
`hot_loading_unavailable` at boot.

```yaml
hot_loading:
  enabled: true
  registry:
    base_url: https://registry.modelcontextprotocol.io/v0
    timeout_s: 10.0
    max_retries: 3
  cache:
    ttl_s: 3600
    max_entries: 1000
  trusted_namespaces: ["io.github.acme/"]
  allow_force_unverified: false
  inherit_env: []
  secrets:
    allow:
      "io.github.acme/weather": [WEATHER_API_KEY]
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Enable runtime loading from the registry |
| `trusted_namespaces` | `list[str]` | `[]` | Registry name prefixes whose entries are verified. Matching is case-sensitive and by whole segment: a missing trailing `/` is added, so `io.github.acme/` matches `io.github.acme/weather` but not `io.github.acmeevil/weather` or `io.github.acme.labs/weather`. An empty prefix, whitespace, `*` or `//` refuses the configuration. Empty: every entry is unverified and refused |
| `allow_force_unverified` | `bool` | `false` | Whether the `force_unverified` argument of `hangar_load` may load an entry that is not verified. `false`: the argument is ignored. Anything but a YAML boolean refuses the configuration |
| `inherit_env` | `list[str]` | `[]` | Variable names a hot-loaded server takes from the gateway's environment, on top of a fixed base (`PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `LC_ALL`, `LC_CTYPE`, `TZ`, `TMPDIR`, `TMP`, `TEMP` and the Windows equivalents). Nothing else is inherited: list a proxy, a CA bundle or `UV_*`/`npm_config_*` settings here if `uvx` or `npx` need them |
| `secrets.allow` | `dict[str, list[str]]` | `{}` | Exact registry name -> the variables that server may receive. A variable its entry asks for and that is not listed is reported missing and never looked up. A listed one is read from the gateway's environment, then `~/.config/mcp-hangar/secrets/<registry name>/<NAME>`, then `~/.config/mcp-hangar/secrets/<NAME>`. Two keys that differ only in case refuse the configuration |
| `registry.base_url` | `str` | `https://registry.modelcontextprotocol.io/v0` | Registry API base URL |
| `registry.timeout_s` | `float` | `10.0` | Registry request timeout in seconds |
| `registry.max_retries` | `int` | `3` | Retry attempts for registry requests |
| `cache.ttl_s` | `int` | `3600` | TTL for cached registry lookups, in seconds |
| `cache.max_entries` | `int` | `1000` | Maximum entries in the registry lookup cache |

*Since 2.30.0* the four trust keys are the operator's decisions about what a
registry entry, written by whoever published it, may get; each defaults to
refusing. They apply at startup and on every reload, and each load reads the
ones in force. An absent section trusts nothing and binds no secret. A
hot-loaded server runs as the gateway's user, so `trusted_namespaces` is the
boundary: the server can read whatever that user can, whatever Hangar hands it.
Statically configured servers are unaffected by `inherit_env` and
`secrets.allow`.

## `event_store`

Persist domain events for audit and replay.

```yaml
event_store:
  enabled: true
  driver: sqlite
  path: data/events.db
  allow_memory_fallback: false
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Enable event persistence |
| `driver` | `str` | `sqlite` | Storage driver: `sqlite` or `memory`. Any other value refuses to start |
| `path` | `str` | `data/events.db` | SQLite database path (sqlite driver only) |

With a [`persistence`](#persistence) backend selected, the event log lives in
that backend.
| `allow_memory_fallback` | `bool` | `false` | Permit degrading to an in-memory store when a durable driver cannot initialize, instead of refusing to start |

### Durable-store fail-fast

When a durable driver (`sqlite`) cannot initialize its store -- for example the
`path` is not writable -- Hangar **refuses to start** rather than silently
degrading to a non-durable in-memory store. To opt into the fallback, set
`driver: memory` or `allow_memory_fallback: true`.

If the store degrades to in-memory while a durable driver was configured,
`/health/ready` returns **503** (the process stays live, but reports not-ready)
so an orchestrator does not route traffic to an instance that is silently
dropping its audit trail.

## `persistence`

*Since 2.5.0.* One storage decision for everything the gateway keeps: the event
log and its delivery mark, server configuration, the audit trail, saga state,
approvals, API keys, roles, tool-access policies, metric history and the
management lease.

```yaml
persistence:
  backend: postgresql
  postgresql:
    host: db.internal.example
    port: 5432
    user: hangar
    password: ${HANGAR_DB_PASSWORD}
    database: mcp_hangar
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `backend` | `str` | -- | `sqlite` or `postgresql`. Omit the block entirely and each subsystem configures its own storage as before |
| `<backend name>` | `map` | -- | Passed to that backend untouched. `data_dir` means nothing to PostgreSQL and `host` means nothing to SQLite |

The block under the backend's own name is handed to its factory as-is, so the
two never have to know each other's vocabulary.

**A backend serves every concern or it is refused.** Selection checks all of
them and names every missing one at once. A backend cannot be half-configured:
that is what made it possible to select PostgreSQL and silently lose
tool-access policy management before 2.5.0.

**A contradiction is refused rather than resolved.** Selecting a backend while
a legacy per-subsystem key names a different one fails at startup. Every
precedence rule silently ignores half of what you wrote, and the half that
loses is the one you wrote most recently. `memory` is exempt -- it is a testing
choice rather than a storage backend.

**Which one to choose.** `sqlite` is the standalone answer: files under one
directory, nothing to install, nothing to run, and not shareable between
processes. `postgresql` is the only one several gateways can share, and is
therefore required for more than one replica -- see `coordination` below and
[Running more than one replica](../cookbook/25-multiple-replicas.md).

**`postgresql` needs its driver installed.** `psycopg2` is an extra rather than
a base dependency -- `pip install mcp-hangar[postgres]`. The published image
ships it, so image and chart deployments are unaffected; a plain
`pip install mcp-hangar` is not, and the first connection raises `psycopg2 is
required for PostgreSQL`.

No migration is provided between backends. Selecting PostgreSQL on a gateway
that has been running on SQLite starts an empty database.

## `coordination`

*Since 2.5.0.* Declares that these replicas are meant to be **one** gateway
rather than several independent ones. Present only for multi-replica
deployments.

```yaml
coordination:
  lease_ttl_s: 15
  renew_interval_s: 5
  renew_deadline_s: 10
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `lease_ttl_s` | `float` | `15.0` | How long a management tenure lasts without renewal |
| `renew_interval_s` | `float` | `5.0` | How often the holder renews, and how often a follower retries |
| `renew_deadline_s` | `float` | `10.0` | How long this instance will go without a *successful* renewal before it gives the lease up on its own. Must be under `lease_ttl_s` |

The defaults mirror Kubernetes leader election. Shorter values replace a dead
leader sooner and make a garbage-collection pause likelier to cost a live one
its lease; a fleet whose manager keeps changing converges worse than one whose
manager is occasionally slow.

`renew_deadline_s` is deliberately under the TTL. An unreachable database is
not an answer: the tenure expires on its clock whether or not this instance can
read it, so the instance gives up slightly early rather than slightly late.

**This block requires a shareable backend.** Configuring it with `sqlite`
refuses to start, because replicas that cannot share storage are not a cluster
-- each would hold its own fleet and its own lease and they would never notice
each other. Either use `postgresql`, or remove the block to run this as a
single gateway.

## `logging`

Log output configuration.

```yaml
logging:
  level: INFO
  json_format: false
  file: /var/log/mcp-hangar.log
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `level` | `str` | `"INFO"` | Log level: `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `json_format` | `bool` | `false` | Enable structured JSON logging |
| `file` | `str` | -- | Log file path |

`--log-level`, `--log-file` and `--json-logs` (and `MCP_LOG_LEVEL` /
`MCP_JSON_LOGS`) win over this block, with one exception: a level of `INFO`
cannot be told apart from the default, so `logging.level` wins over it.

## `observability`

Tracing and OTLP audit export.

### `tracing` sub-section

```yaml
observability:
  tracing:
    enabled: true
    otlp_endpoint: http://localhost:4317
    service_name: mcp-hangar
    console_export: false
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Enable OpenTelemetry tracing |
| `otlp_endpoint` | `str` | `"http://localhost:4317"` | OTLP exporter endpoint |
| `service_name` | `str` | `"mcp-hangar"` | Service name for traces |
| `jaeger_host` | `str` | -- | Jaeger agent host |
| `jaeger_port` | `int` | `6831` | Jaeger agent port |
| `console_export` | `bool` | `false` | Export traces to console (development) |
| `caller_ids` | `bool` | `false` | Put user, agent and session ids on spans. `MCP_TRACING_CALLER_IDS` wins over it |

The environment variables in [Observability / Tracing](#observability--tracing)
win over these keys.

### `audit` sub-section

```yaml
observability:
  audit:
    enabled: true
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Export audit records as OTLP logs. They go only to an endpoint set explicitly, in `tracing.otlp_endpoint` or `OTEL_EXPORTER_OTLP_ENDPOINT`, never to the default. Independent of `tracing.enabled`. `MCP_AUDIT_EXPORT_ENABLED` wins over it |

### `langfuse` sub-section (removed in 2.25.0)

`observability.langfuse` is removed with the Langfuse adapter, which nothing
called after 2.22.0 ([mcp-hangar#1683](https://github.com/mcp-hangar/mcp-hangar/issues/1683)).
`scrub_inputs` or `scrub_outputs` in the block **refuses the boot**, whatever
its value; any other key in it is reported as unknown -- a warning, or a
refusal under `HANGAR_CONFIG_STRICT` and in `mcp-hangar config check`. Delete
the block. Langfuse takes Hangar's spans over OTLP; see
[Langfuse](#langfuse).

## `auth`

Authentication and authorization.

```yaml
auth:
  enabled: true
  allow_anonymous: false
  api_key:
    enabled: true
    header_name: X-API-Key
  oidc:
    enabled: false
    issuer: https://auth.example.com
    audience: mcp-hangar
    resource_uri: https://hangar.example.com
    issuers:
      - issuer: https://issuer-a.example.com
        audience: https://hangar.example.com
        jwks_uri: https://issuer-a.example.com/jwks
  rate_limit:
    enabled: true
    max_attempts: 10
    window_seconds: 60
    lockout_seconds: 300
```

> **Note:** The `auth.rate_limit` block above configures login-attempt lockout
> (failed authentication throttling), distinct from the runtime command-bus
> token-bucket limiter that throttles command dispatch.

Since 1.5.0 the command-bus token-bucket limiter is configurable via a top-level
`rate_limit` block; its values take precedence over the `MCP_RATE_LIMIT_RPS` /
`MCP_RATE_LIMIT_BURST` environment variables (which remain a fallback). Omit the
block to keep the env/default behavior (10 rps, burst 20):

```yaml
rate_limit:
  rps: 10     # tokens refilled per second (default 10)
  burst: 20   # burst capacity / bucket size (default 20)
  per_caller: # optional; off when absent
    rps: 2
    burst: 5
```

That budget is shared by every caller. `per_caller` adds a budget of each
caller's own under it, a caller being its tenant and principal (every
anonymous caller counts as one). It needs both `rps` (a number above 0) and
`burst` (an integer of at least 1), and anything else refuses the config. The
listing and inspection tools are not charged. Both budgets are per replica.

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `false` | Enable authentication |
| `allow_anonymous` | `bool` | `false` | Allow unauthenticated requests |
| `api_key.enabled` | `bool` | `true` | Enable API key authentication |
| `api_key.header_name` | `str` | `X-API-Key` | HTTP header name for API key |
| `oidc.enabled` | `bool` | `false` | Enable OpenID Connect authentication |
| `oidc.issuer` | `str` | -- | OIDC issuer URL |
| `oidc.audience` | `str` | -- | Expected token audience |
| `oidc.jwks_uri` | `str` | -- | JWKS endpoint |
| `oidc.client_id` | `str` | -- | Optional client ID for additional validation |
| `oidc.resource_uri` | `str` | -- | Public resource URI. When set, this is advertised in RFC 9728 metadata and enforced as JWT `aud` for all issuers. |
| `oidc.issuers` | `list[dict]` | `[]` | Multi-issuer trust entries. When non-empty, these override the legacy top-level `oidc.issuer`. |
| `oidc.issuers[].issuer` | `str` | inherited | Trusted OIDC issuer URL |
| `oidc.issuers[].audience` | `str` | inherited | Expected audience when `resource_uri` is unset |
| `oidc.issuers[].jwks_uri` | `str` | inherited | JWKS endpoint for this issuer |
| `oidc.issuers[].client_id` | `str` | inherited | Optional client ID for additional validation |
| `oidc.issuers[].max_token_lifetime_seconds` | `int` | inherited | Maximum JWT lifetime for this issuer; `0` disables the check |
| `oidc.issuers[].allowed_tenants` | `list[str]` | -- | *Since 2.34.2.* Tenants this issuer may assert: a token whose tenant claim is not a string in the list, or names no tenant, is refused. Must be a non-empty list of non-empty strings; per issuer only (at the top level of `oidc` it refuses the configuration). With two or more issuers and any unbound, boot logs `oidc_issuers_not_bound_to_tenants`. A `global` role grant is still shared across issuers. See [Authentication](../guides/AUTHENTICATION.md) |
| `oidc.issuers[].<other>` | -- | inherited | Each issuer may also override `subject_claim`, `groups_claim`, `email_claim`, `tenant_claim`, `session_id_claim`, `require_tenant`, `strict_tenant_audience` and `tenant_audiences` |
| `oidc.subject_claim` | `str` | `sub` | JWT subject claim field |
| `oidc.groups_claim` | `str` | `groups` | JWT groups claim field |
| `oidc.email_claim` | `str` | `email` | JWT email claim field |
| `oidc.tenant_claim` | `str` | `tenant_id` | JWT tenant claim field |
| `oidc.session_id_claim` | `str` | `sid` | JWT session id claim field |
| `oidc.max_token_lifetime_seconds` | `int` | `3600` | Maximum accepted JWT lifetime (`exp - iat`); `0` disables the check. `MCP_JWT_MAX_TOKEN_LIFETIME` wins over it |
| `oidc.clock_skew_leeway_seconds` | `int` | `60` | Leeway applied to `exp`/`nbf`/`iat` validation to absorb clock skew between Hangar and the issuer |
| `oidc.require_tenant` | `bool` | `false` | **Fail-closed multi-tenant gate.** When `true`, a trusted token whose tenant claim is missing or empty is rejected instead of falling back to an untenanted principal |
| `oidc.strict_tenant_audience` | `bool` | `false` | Opt-in strict per-tenant audience binding (RFC 8707): the token's audience must match the audience mapped to its claimed tenant in `tenant_audiences`, so a token minted for one tenant cannot be replayed as another |
| `oidc.tenant_audiences` | `dict[str, str]` | `{}` | Explicit tenant -> expected audience/resource URI map, used when `strict_tenant_audience` is `true` |
| `opa.enabled` | `bool` | `false` | Enable Open Policy Agent authorization |
| `opa.url` | `str` | `http://localhost:8181` | OPA server URL |
| `opa.policy_path` | `str` | `v1/data/mcp/authz/allow` | OPA policy path |
| `opa.timeout` | `float` | `5.0` | OPA request timeout in seconds. Above 0, and written in the file: a value from `${VAR}` refuses the configuration |
| `opa.require_both` | `bool` | `false` | *Since 2.34.2.* `true`: RBAC and OPA must both allow, so OPA can only refuse more. `false`: OPA is asked only when RBAC denies, and its allow overrides that deny with no tenant scope (boot logs `opa_may_widen_rbac`). Anything but a boolean refuses the configuration |
| `storage` | `dict` | `driver: memory` | Auth storage configuration (driver, path, host, etc.) |
| `rate_limit` | `dict` | -- | Auth-specific rate limiting |
| `role_assignments` | `list[dict]` | -- | Role assignment rules. *Since 2.34.2* reconciled at every boot with auth on: on a durable store a grant the list applied and no longer holds is revoked; grants made through the API or `bootstrap-admin` are never revoked |
| `stdio.principal` | `dict` | -- | The caller a stdio session is declared to be (see below). Ignored over HTTP |

### What `auth` refuses

*From the first release after 2.44.0.* A key or a value under `auth` that Hangar
cannot read refuses the configuration, with or without `HANGAR_CONFIG_STRICT`:
the gateway does not start, a reload keeps what is running, and
[`mcp-hangar config check`](cli.md#config-check) exits 1 and names the path.
Earlier releases warned, or skipped the entry without a word.

| Refused | Write instead |
| --- | --- |
| An unknown key at any depth, such as `oidc.issuers[].audiance` | The key's correct name, or delete it |
| A text setting that is not text, such as `storage.password: 12345` | The value in quotes |
| A number in quotes, a fraction where a whole number belongs, or a number out of range | A plain number. `oidc.max_token_lifetime_seconds: 0` turns the limit off; a negative number does not |
| A boolean that is not a YAML boolean, such as `"true"` | `true` or `false` |
| A key with nothing after it | Delete the key to get its default. Only `auth`, `stdio`, `jwks_uri` and `client_id` may be empty |
| A `role_assignments` entry without a `principal` or a `role`, or with a `scope` other than `global` or `tenant:<id>` | A complete entry, or none |
| `role_assignments` or `oidc.issuers` that is not a list of mappings | A list, one mapping per entry |
| `tenant_audiences` that is not a mapping, or an entry with an empty tenant or audience | One non-empty audience per tenant |
| A `stdio` block without a `principal`, or with `roles` that is not a list of names | A complete principal, or no `stdio` block |
| An unknown `storage.driver`, also while `enabled` is false | `memory`, `sqlite`, `postgresql` or `event_sourcing` |

A number may come from `${VAR}`, with two exceptions that refuse:
`opa.timeout` and `oidc.clock_skew_leeway_seconds`. Write those in the file.

### `auth.stdio.principal` -- who the caller is over stdio

*Since 2.18.0.*

A stdio server is not listening on anything. It was **spawned** -- by Claude
Code, Cursor, Claude Desktop or a shell -- as a child of a session the operating
system already authenticated, and a credential kept in the same file that
declares the principal would authenticate the file rather than the caller. So
this block declares an identity and Hangar checks nothing:

```yaml
auth:
  stdio:
    principal:
      id: local-user      # required
      tenant_id: local    # required
      roles: [viewer]     # optional; defaults to [viewer]
```

Why it matters: identity reaches Hangar through HTTP middleware, which a stdio
process never enters. Without this block a stdio caller is anonymous, and
`tool_access.mode: front_door` -- which is fail-closed on identity -- serves it
zero tools:

```text
empty_projection reason=no_identity -- front_door served zero tools because the
caller carried no tenant identity. Fail-closed deny, not an empty catalogue.
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `id` | `str` | -- | Principal id. Required: a block without one, or without a `tenant_id`, refuses the configuration. In 2.44.0 and earlier the block was ignored |
| `tenant_id` | `str` | -- | Tenant the caller belongs to. Scopes tool-access rules and per-tenant pins. Required |
| `roles` | `list[str]` | `[viewer]` | Roles resolved through the ordinary RBAC table. `viewer` is read-only; `[]` projects no `hangar_*` tools at all |

Behaviour worth knowing:

- **HTTP ignores the block.** It has a credential channel and keeps using it.
- **Absent, nothing changes.** The caller is anonymous, exactly as before 2.18.0.
- **The management surface follows `roles` on a front door, or with auth on.**
  With `tool_access.mode: front_door` or `auth.enabled: true`, a `viewer` client
  sees the read-only `hangar_*` tools (`hangar_status`, `hangar_health`,
  `hangar_list`, …) and none that can start, stop or reconfigure anything. With
  auth off in `egress` mode, the default, every `hangar_*` management tool is
  allowed whatever the roles say; since 2.34.2 boot logs
  `stdio_principal_roles_not_enforced` in that case. Calling the upstreams' own
  tools does not depend on those roles.
- **Per-tenant pins for this tenant become matchable.** Hangar refuses at boot
  when per-tenant pins are declared that no caller could carry; a declared stdio
  principal is such a caller, for its own `tenant_id`.
- **Anyone who can write this file can name any principal.** On a laptop that is
  the same person. On a shared host, the file's permissions are the control.

The decision and its trade-offs are recorded in
[ADR-026](../adr/ADR-026-stdio-is-an-authenticated-transport.md).

## `config_reload`

Hot-reload configuration. See the [Hot-Reload Reference](hot-reload.md) for full details.

```yaml
config_reload:
  enabled: true
  use_watchdog: true
  interval_s: 5
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `enabled` | `bool` | `true` | Enable automatic config file watching |
| `use_watchdog` | `bool` | `true` | Use watchdog library for file system events |
| `interval_s` | `int` | `5` | Polling interval in seconds (fallback when watchdog unavailable) |

## `groups`

MCP Server groups are configured inside the `mcp_servers` section with `mode: group`. A group load-balances requests across multiple member MCP servers.

```yaml
mcp_servers:
  llm-group:
    mode: group
    strategy: round_robin
    min_healthy: 1
    auto_start: true
    description: LLM mcp_server pool
    health:
      unhealthy_threshold: 2
      healthy_threshold: 1
    circuit_breaker:
      failure_threshold: 10
    tools:
      allow_list: ["generate_*"]
    canary:
      member: llm-2
      split_pct: 10
      pinned_tenants:
        "tenant:beta": llm-2
    members:
      - id: llm-1
        mode: subprocess
        command: [python, -m, llm_server]
        weight: 70
        priority: 1
      - id: llm-2
        mode: subprocess
        command: [python, -m, llm_server]
        weight: 30
        priority: 2
```

| Key | Type | Default | Range | Description |
| ----- | ------ | --------- | ------- | ------------- |
| `mode` | `str` | -- | `"group"` | Must be `"group"` |
| `strategy` | `str` | `"round_robin"` | round_robin, weighted_round_robin, least_connections, random, priority | Load balancing strategy. An unknown value logs `unknown_strategy_using_default` and uses `round_robin` |
| `min_healthy` | `int` | `1` | >= 1 | Members in rotation, not `dead`, needed for the group `healthy` state and to close an open circuit |
| `auto_start` | `bool` | `true` | -- | Auto-start members when the group is created |
| `description` | `str` | -- | -- | Group description |
| `health.unhealthy_threshold` | `int` | `2` | >= 1 | Consecutive failures before removing member from rotation |
| `health.healthy_threshold` | `int` | `1` | >= 1 | Consecutive successes before re-adding member to rotation |
| `circuit_breaker.failure_threshold` | `int` | `10` | >= 1 | Failures in a row, across the group's members, before the circuit opens. A success ends the run. The circuit has no reset timer: it closes once `min_healthy` members are back in rotation |
| `tools` | `dict` | -- | -- | Group-level tool access policy (`allow_list`, `deny_list`, `approval_list`, `approval_timeout_seconds`, `approval_channel`) -- see [`tools` dual format](#tools-dual-format) |
| `canary.member` | `str` | -- | -- | Member that receives canary split traffic |
| `canary.split_pct` | `int` | `0` | 0--100 | Deterministic percentage of tenants routed to `canary.member` |
| `canary.pinned_tenants` | `dict[str, str]` | `{}` | -- | Tenant ID to member ID pins; explicit pins win over split routing |
| `members` | `list[dict]` | `[]` | -- | Member MCP server configurations |
| `max_concurrency` | `int` | -- | >= 0 | Concurrency limit for calls that name the group |
| `access`, `tool_projection`, `header_exposure` | `dict` | -- | -- | The same blocks as on a server, applied to the group |

A group's circuit closes once `min_healthy` members are back in rotation, after
a passing health check or a completed start; it has no timer.
`circuit_breaker.reset_timeout_s` was removed in 2.20.0 because it never had an
effect. A config that still sets it loads and logs `unknown_config_key`;
`HANGAR_CONFIG_STRICT=1` and `mcp-hangar config check` refuse it. See
[MCP Server Groups → Circuit Breaker](../guides/MCP_SERVER_GROUPS.md#circuit-breaker).

### Member configuration

A member whose `id` names a server declared under `mcp_servers` is that server:
its entry reads only the keys below, and any other key logs
`group_member_entry_settings_ignored`. A member with no such server is built
from its own entry, which then takes all standard MCP server keys (`mode`,
`command`, `image`, `endpoint`, `env`, etc.) and must say how to run it, or the
config is refused. The member keys are:

| Key | Type | Default | Range | Description |
| ----- | ------ | --------- | ------- | ------------- |
| `id` | `str` | -- | -- | Unique member ID (required) |
| `weight` | `int` | `1` | 1--100 | Weight for weighted_round_robin and random strategies |
| `priority` | `int` | `1` | 1--100 | Priority for priority strategy (lower number = higher priority) |
| `tools` | `dict` | -- | -- | Member-level tool access policy, same keys as the group-level block |

## `resource_links`

Bounds how many handed-out `resource_link` references the front door remembers
per tenant. A projected link is what a caller redeems to read an upstream
resource, so the map has to be bounded or a caller that mints links forever
exhausts the replica.

```yaml
resource_links:
  max_per_tenant: 4096
```

| Field | Type | Default | Description |
| ----- | ------ | ------- | ------------- |
| `max_per_tenant` | `int` | `4096` | Remembered links per tenant. Must be a positive integer; omit the key to keep the default. |

Eviction is per tenant and oldest-first, so one tenant's traffic cannot forget
another's links. Redeeming a link that has been evicted fails as if it never
existed, which is the trade the cap buys.

Watch `mcp_hangar_resource_links_evicted` when tuning it. Its `reason` label
separates the two causes: `tenant_cap` (a tenant hit its own cap) from
`tenant_map_cap` (a whole tenant was dropped because too many tenants were
seen). Sustained `tenant_cap` means this value is too low for the workload;
`tenant_map_cap` means identity churn, not link volume.

The map is per replica and in memory, so links do not survive a restart and are
not readable from another replica.

## `tool_access`

Selects the gateway topology, and in `front_door` what a replica must have
projected before it reports ready.

```yaml
tool_access:
  mode: front_door
  required_catalogue:
    servers: [payments, search-pool]
    retry_for_s: 600
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `mode` | `str` | `egress` | `egress` or `front_door`. Any other value refuses the config. A reload cannot change it |
| `required_catalogue.servers` | `list[str]` | -- | Server or group ids that must have been projected once before `/health/ready` answers 200. A group is met by any one member. Must be a non-empty list of ids declared in `mcp_servers` |
| `required_catalogue.retry_for_s` | `float` | `600` | How long readiness waits for the list, and the missing servers are retried, counted from the first config apply. Must be above 0 |

With `mode: front_door`, every entry in `mcp_servers` must also set
`tool_projection.flat` (2.37.0+), or the configuration refuses to start; see
[What a front door serves](#what-a-front-door-serves-tool_projectionflat).

`required_catalogue` applies in `front_door` only; in `egress` it is checked and
ignored. Where several replicas take the management lease, a required server
in a local mode (subprocess or docker) refuses the config, because only the
lease holder may start one. See the [front-door guide](../guides/FRONT_DOOR.md).

## `http`

```yaml
http:
  graceful_shutdown_timeout_s: 90
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `graceful_shutdown_timeout_s` | `int` | *(unset)* | How long `serve --http` waits for the MCP requests and batches in flight once told to stop. Unset waits as long as they take. Must be a positive integer. Read when the HTTP server starts, so a reload checks it but does not apply it |

*Since 2.34.4* a stopping `serve --http` waits for the MCP requests in flight
before it lets their streams close, so each caller gets its response. A
2026-07-28 `subscriptions/listen` stream is not waited for. Once the bound runs
out:

- each `hangar_call` or front-door tool call still running is abandoned, and its
  caller gets a JSON-RPC error on the same stream, with code `-32000` and
  `data.reason: "shutdown"` (`http_shutdown_abandoned_calls` in the log). The
  call may or may not have taken effect upstream;
- any other request still running (`hangar_start`, `hangar_warm`, a cold
  `hangar_tools`, a resource read) gets no answer: its connection ends
  (`http_shutdown_bound_exceeded`);
- the servers are stopped and the process exits within about the bound plus the
  component shutdown, ending itself 2 seconds after that if something still
  holds it (`http_exit_forced`).

Before 2.34.4 a stop cut the stream of every call in flight at once, so the
client saw a transport error while the call ran on upstream, and the process
lived as long as its slowest call whatever the bound said. In Kubernetes, keep
`terminationGracePeriodSeconds` above the bound plus a few seconds. Stdio is
unaffected by this key.

## `ssrf`

```yaml
ssrf:
  trusted_networks: ["10.96.0.0/12"]
```

| Key | Type | Default | Description |
| ----- | ------ | --------- | ------------- |
| `trusted_networks` | `list[str]` | `[]` | Private networks (CIDRs) that a remote endpoint registered through `POST /api/mcp_servers` may resolve into. An address in a private range passes only inside one of them. Both the registration check and the per-request connect-time check read the list, so a reload that narrows it refuses the next connection. Since 2.27.0 |

Without the section, the API refuses every private endpoint, as before. The
Kubernetes operator needs it to register a `mode: remote` MCPServer whose
endpoint is an in-cluster Service; list the cluster's Service range.

- **Who it applies to:** every caller allowed to register a server
  (`mcp_servers:write`), not only the operator. Keep the list as narrow as the
  servers need.
- **What the Service range holds:** the kube-apiserver's ClusterIP and every
  other Service in the cluster. Add the pod range only for headless Services.
- **What it never covers:** loopback, link-local (the cloud metadata endpoint
  among it) and the unspecified ranges are refused at startup and on reload,
  and so is a CIDR with host bits set (`10.96.0.1/12`). A name that resolves
  to a trusted and an untrusted private address is refused.
- **Endpoints declared in `config.yaml`:** not affected; see
  [`mode: remote` and the SSRF policy](#mode-remote-and-the-ssrf-policy).

With the Helm chart, set it through `extraConfig`:

```yaml
extraConfig:
  ssrf:
    trusted_networks: ["10.96.0.0/12"]
```

## `relay_tasks_enabled`

A top-level boolean, default `true`: the kill switch for the governed task
relay. See [Governed tasks](../guides/GOVERNED_TASKS.md).

## Unknown keys

A key Hangar does not read is **kept and ignored**. It does not fail, and it does
not warn about anything except itself -- so the setting simply never applies, and
the consequence turns up somewhere else:

<!-- Deliberately wrong, so it is not a ```yaml block: the docs CI checks every
     yaml config block against the product's schema and would reject this one. -->

```text
mcp_servers:
  math:
    mode: subprocess
    commandd: [python, -m, server]   # a server that will not start
    idle_tt1_s: 60                   # a digit for an l; idle stop never happens

logging:
  levell: DEBUG                      # the log level does not change
```

Each of those loads. The first reads as a broken server, the second as a memory
leak, and the third as nothing at all until someone looks for a `DEBUG` line.

Hangar reports these on load:

```text
unknown_config_key  detail=logging has unknown key(s) ['levell']; allowed keys:
['file', 'json_format', 'level']
```

**Throughout 2.x it warns and starts. From 3.0.0 it refuses.** Set
`HANGAR_CONFIG_STRICT=1` to refuse now -- worth doing in CI and in staging. Any
`unknown_config_key` warning in your logs is a configuration that will not load
after the 3.0.0 upgrade.

`auth` does not wait for 3.0.0: from the first release after 2.44.0 an unknown
key anywhere under it refuses the configuration. A typo there, such as
`enabledd: true`, used to leave authentication off. See
[What `auth` refuses](#what-auth-refuses).

To check a file without starting a gateway, use
[`mcp-hangar config check`](cli.md#config-check), which is always strict and
exits non-zero on an unknown key.

### What is checked

Top-level section names, the direct keys of each section, and the keys of an
`mcp_servers.<id>` spec. Not keys deeper than that: below that level there is no
single place in the product that enumerates them, and a schema assembled from
twenty readers would drift into rejecting valid configuration -- a worse failure
than accepting a typo.

`truncation` is the exception at section level: its keys are not checked.
`auth` is checked at every depth. Some other blocks below that level check their own keys and refuse an unknown one
whatever the strict setting: `execution.tenant_limits`, `rate_limit.per_caller`
and `tool_access.required_catalogue`.

One thing the check will not catch, because both spellings are real:
`rate_limit` exists at the top level, where it takes `rps` and `burst`, **and**
under `auth`, where it does not. The top-level keys refuse under `auth`, but the
`auth` keys at the top level only warn, and there they throttle nothing.

## Environment Variables

Environment variables override corresponding YAML settings. Variables follow the `MCP_` prefix convention. Third-party integrations (OpenTelemetry, Langfuse, Jaeger) use their standard prefixes.

### Server / CLI

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_CONFIG` | -- | Path to YAML configuration file. A `--config` on the command line wins over it; without either, `./config.yaml` if present, else `~/.config/mcp-hangar/config.yaml` |
| `MCP_MODE` | `"stdio"` | Server mode: `stdio` or `http` |
| `MCP_HTTP_HOST` | `"127.0.0.1"` | HTTP bind host, the same as `--host`. A non-loopback host without authentication refuses to start unless `--unsafe-no-auth` is passed, and needs the host names clients use in `MCP_TRUSTED_HOSTS`. The published container image passes `--host 0.0.0.0` |
| `MCP_HTTP_PORT` | `8000` | HTTP bind port |
| `MCP_LOG_LEVEL` | `"INFO"` | Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `MCP_JSON_LOGS` | `"false"` | Enable structured JSON logging |
| `HANGAR_CONFIG_STRICT` | -- | `1`, `true`, `yes` or `on` refuses a config with an unknown key, or (*since 2.44.0*) a value logged as `invalid_config_value`, instead of warning. See [Unknown keys](#unknown-keys) |

### Security / Runtime

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_RATE_LIMIT_RPS` | `"10"` | Rate limit: requests per second |
| `MCP_RATE_LIMIT_BURST` | `"20"` | Rate limit: burst size |
| `MCP_ALLOW_ABSOLUTE_PATHS` | `"false"` | Allow absolute paths in input validation |
| `MCP_MAX_RESPONSE_BYTES` | -- | Wins over `execution.max_response_bytes`; a server's own `max_response_bytes` wins over both |
| `MCP_ALLOWED_COMMANDS` | -- | Comma-separated executable base names a subprocess server may start. Set, it **replaces** the built-in allow-list (see `command` under [`mcp_servers`](#mcp_servers)) rather than adding to it |

### Host, proxy and CORS

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_TRUSTED_HOSTS` | `"localhost,127.0.0.1,::1,testserver"` | Comma-separated `Host` header values the gateway answers. Another host gets `400` on `/api` and `421` on `/mcp`; `/health/*` and `/metrics` are served for any host. `*` turns the check off. Set it to the names clients reach the gateway by (Service, Ingress host) |
| `MCP_TRUSTED_PROXIES` | `"127.0.0.1,::1"` | Comma-separated addresses or CIDRs whose `X-Forwarded-For` is believed when resolving the client address (rate limiting, audit). An entry that does not parse is logged as `trusted_proxy_invalid` and skipped |
| `MCP_CORS_ORIGINS` | `"http://localhost:5173"` | Comma-separated origins allowed for cross-origin browser requests and WebSocket `Origin`. Each needs a scheme and no wildcard; if none is valid the default is used |
| `MCP_CORS_CREDENTIALS` | `"false"` | `true` allows credentialed cross-origin requests |

### Persistence

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_PERSISTENCE_ENABLED` | `"false"` | Enable state persistence |
| `MCP_DATABASE_PATH` | `"data/mcp_hangar.db"` | SQLite database file path |
| `MCP_DATABASE_WAL` | `"true"` | Enable WAL mode for SQLite |
| `MCP_AUTO_RECOVER` | `"true"` | Auto-recover persisted state on startup |
| `HANGAR_INSTANCE_LABEL` | hostname | *Since 2.5.0.* Prefix for this instance's identity, which appears on every event it produces. Under Kubernetes, set it from the downward API (`metadata.name`); the hostname is that same pod name, which is why it is the fallback. It is a **label**, not the identity: a per-process suffix is always appended, so replicas rolled from one ConfigMap cannot end up sharing an id |

### Observability / Tracing

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_TRACING_ENABLED` | `"true"` | Enable OpenTelemetry tracing |
| `MCP_TRACING_CONSOLE` | from config | Enable console trace export |
| `MCP_TRACING_CALLER_IDS` | from config | Put user, agent and session ids on spans |
| `MCP_AUDIT_EXPORT_ENABLED` | from config | Export audit records as OTLP logs (`observability.audit.enabled`) |
| `MCP_ENVIRONMENT` | `"development"` | Deployment environment label |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `"http://localhost:4317"` | OTLP exporter endpoint |
| `OTEL_SERVICE_NAME` | `"mcp-hangar"` | OpenTelemetry service name |
| `JAEGER_HOST` | -- | Jaeger agent host |
| `JAEGER_PORT` | `6831` | Jaeger agent port |

### Langfuse

Langfuse is configured with the standard OpenTelemetry trace exporter
variables, not with Hangar settings. It takes OTLP over HTTP only:

| Variable | Value |
| ---------- | --------- |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | `https://cloud.langfuse.com/api/public/otel/v1/traces`, or `https://<your-host>/api/public/otel/v1/traces` |
| `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` | `http/protobuf` |
| `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | `Authorization=Basic%20<base64 of public_key:secret_key>,x-langfuse-ingestion-version=4` |

Use the `TRACES_` variables: `OTEL_EXPORTER_OTLP_ENDPOINT` also turns on OTLP
audit log export, which Langfuse does not accept. See
[Cookbook 08](../cookbook/08-observability-langfuse.md).

!!! note "Removed in 2.25.0: `MCP_LANGFUSE_*` and `HANGAR_LANGFUSE_*`"
    `MCP_LANGFUSE_SCRUB_INPUTS`, `MCP_LANGFUSE_SCRUB_OUTPUTS`,
    `HANGAR_LANGFUSE_SCRUB_INPUTS` and `HANGAR_LANGFUSE_SCRUB_OUTPUTS`, set to
    any value, refuse the boot with a `ConfigurationError` naming them.
    `MCP_LANGFUSE_ENABLED`, `MCP_LANGFUSE_SAMPLE_RATE`,
    `HANGAR_LANGFUSE_ENABLED` and `HANGAR_LANGFUSE_SAMPLE_RATE` are named in a
    `langfuse_settings_removed` warning, and the boot continues. Nothing read
    them to any effect after 2.22.0. `LANGFUSE_PUBLIC_KEY`,
    `LANGFUSE_SECRET_KEY` and `LANGFUSE_HOST` are the Langfuse SDK's own
    variables, and Hangar leaves them alone.

### Deprecated Variables

`HANGAR_LICENSE_KEY` is deprecated in v1.3.0. MCP Hangar ignores it and emits a
`DeprecationWarning` when the variable is set. Remove it from deployment
manifests; MCP Hangar is MIT-licensed and no longer uses license keys.

License-tier configuration and API fields were removed in v1.3.0. Remove any
custom deployment checks for `license_tier`, `LicenseTier`, or
`ApplicationContext.license_tier`.

### Container Runtime

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_CONTAINER_RUNTIME` | -- | Force container runtime (`docker` or `podman`) |
| `MCP_CI_RELAX_VOLUME_PERMS` | -- | Relax volume permission checks in CI environments |
| `MCP_CONTAINER_INHERIT_STDERR` | -- | Inherit stderr from container processes |

### Auth

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_JWT_MAX_TOKEN_LIFETIME` | -- | Maximum JWT lifetime in seconds. Wins over `oidc.max_token_lifetime_seconds`; an issuer's own `max_token_lifetime_seconds` wins over both |
