<!-- verified-against: 2.44.0 -->

# What a Verdict Establishes

Hangar's thesis is that every tool call ends in a verdict. This page is the other
half of that: what a given verdict **proves** to someone reading it later — an
auditor with a SIEM export, a second team holding a drift event, a reviewer of an
approval record.

A verdict is three things: an **outcome**, a **reason**, and the **rule that
produced it**. Read a record with all three, and note what is *not* in it. The
columns below are the shape
[`COMPLIANCE_POSTURE.md` §5](../operations/COMPLIANCE_POSTURE.md) already uses
for the legal layer, applied to the enforcement layer: **establishes / does not
establish / left to the operator**.

Nothing here is forward-looking. Every "establishes" claim is backed by code or
an ADR, and anything not shipped appears only in the middle column.

**Reviewed against 2.44.0.** Every row was re-checked against the release
notes and the code of 2.44.0. What moved since the 2.43.0 review:

- a pin can hold three digests, `structure`, `description` and `annotations`,
  and `mcp-hangar pin` and `init` write that form; a pin of one digest is
  compared as before;
- a change to a tool with a three-digest pin gets a class, and the mismatch
  event says it in `change` and whether the change was refused in `refused`;
- `tool_projection.description_changes: record` serves a plain description
  change under `block` and records it; `refuse` is the default;
- a tool whose pin names another upstream is withheld from the listings under
  `block`, not only refused at the call, and the re-check reports it;
- the result of a pinned task follows the mode of the scope that holds the pin,
  as a call does; it was refused in every mode;
- a tool whose `annotations` hold a value RFC 8785 cannot represent is withheld,
  as any definition without a digest is.

Rows corrected for it: digest pin passed, `pin --check`, digest mismatch and the
listed digest, and a new section,
[what a record from before 2.44.0 lacks](#what-a-record-from-before-2440-lacks).

These change no verdict on this page:

- a failed start answered with a fixed text and the exit code instead of the
  server's own output, and a server's log that redacts the arguments and `env`
  values the server was given;
- the configuration and discovery routes showing a command as program and
  `argument_count`;
- `execution`, `resource_links` and `http` read through one typed model, which
  refuses what was refused before, and `config check` resolving `${VAR}`;
- the approved description and `annotations` kept in the pin ledger, which
  `why --tool` leaves out.

No verdict was removed.

**The 2.43.0 review.** Every row was re-checked against the release
notes and the code of 2.42.0 and 2.43.0. What moved since the 2.41.0 review:

- a tool whose upstream definition cannot be served (it does not validate as an
  MCP `Tool`, or has no digest) is withheld on its own, in every enforcement
  mode, pinned or not (2.42.0);
- the L7 argument rules and the opted-in validators read the answers of a
  2026-07-28 retry (2.42.0) and of a `tasks/update` (2.43.0);
- a call through a group checks the pin of the member it is routed to as well as
  the group's, each in its own mode (2.43.0);
- a stored tool access policy for a group only narrows the policy the file
  declares for the group, and one for a member is stamped with the member's
  server (2.42.0); a server created over REST, or loaded with `hangar_load`,
  starts without the policy stored for an earlier server under its id (2.43.0);
- a JWT that carries a `cnf` claim is refused, and a boolean `auth` setting that
  is not a YAML boolean refuses the configuration (2.42.0);
- a call the upstream answered with a request for input is recorded as
  `input_required`, not as a success, and `hangar_call` reports it as failed
  (2.43.0);
- a `withdrawn`, `withdrawn_prompts` or `withdrawn_resources` value that is not a
  list of names refuses the configuration (2.43.0).

Rows corrected for it: digest pin passed, `pin --check`, digest mismatch, L7
`deny` in Enforce and in Audit, tool access, auth and projection withdrawal, and
a new section,
[what a record from before 2.43.0 lacks](#what-a-record-from-before-2430-lacks).

These change no verdict on this page:

- `mcp-hangar pin --write` and `init` adding a tool the description screen flags
  at its first pin to `tool_projection.withdrawn` (2.43.0): a call of it is
  refused as any withdrawn tool is. The refusal does not say that the screen put
  it there, nor what matched; only the command's output does. It does not
  establish that the description is hostile, and a tool that was not withheld is
  not thereby shown to be safe
  ([upgrade note](../upgrade.md#a-tool-flagged-at-its-first-pin-is-withheld-until-you-release-it));
- `jwt_authenticated`, `authentication_succeeded` and the batch lines logged at
  `DEBUG`, and a server's arguments and `env` values left out of the `INFO`
  start lines (2.43.0): no refusal's line moved;
- a front-door call resolving the called tool alone instead of the whole
  listing, and a batch of one call running on a kept thread (2.42.0);
- a `$` in a `mcp.hangar.volumes` label path refusing the container (2.43.0);
- the trace link from a peer event's delivery to its producer (2.43.0), and
  upstream `http.headers` values redacted in a configuration export (2.42.0);
- MCP SDK 2.4.0 (2.43.0), whose `Mcp-Param-*` validation is unchanged.

No verdict was removed.

**The 2.41.0 review.** Every row was re-checked against the release
notes and the code of 2.39.1 through 2.41.0; the 2.39.1 approval changes were
already in the rows. What moved since the 2.39.0 review:

- a client that gives up on a call held for approval cancels the hold: over
  stdio its request timeout or `notifications/cancelled`, over streamable HTTP
  on the handshake era a `notifications/cancelled` an authenticated principal
  sends (2.40.0); on 2026-07-28 the closed request stream already did;
- a call whose SSE response a handshake-era upstream closes before the answer
  is resumed on a `GET` that names `Last-Event-ID`, a connection the key pin
  checks like any other (2.40.0);
- clearing a stored tool access policy takes effect at once on every replica,
  and a REST delete or `hangar_unload` deletes the server's stored policy
  (2.40.0); a stored policy is stamped with the server it was set for and
  applies only to that server (2.41.0);
- an upstream's `InputRequiredResult` is relayed to a 2026-07-28 caller, whose
  retry passes every gate again; a retry carrying `inputResponses` to a server
  an L7 policy governs is refused before dispatch, and a `requestState` that
  is not the caller's, or was tampered with or expired, is refused `-32602`
  (2.41.0);
- a server a reload declares again starts with its stored L7 policy, as after a
  restart, and the OTLP audit export works on opentelemetry 1.46 (2.41.0).

Rows corrected for it: approval `approved`, `cancelled` and `expired`, tool
access, the key-pinned upstream,
[what a refusal leaves since 2.24.0](#what-a-refusal-leaves-since-2240), and a
new section,
[what a record from before 2.41.0 lacks](#what-a-record-from-before-2410-lacks).

These change no verdict on this page:

- a `tools/list` deciding which `hangar_*` tools to show without an
  authorization decision per tool, and a front-door call of one the caller is
  not shown recording one denial (2.41.0);
- the description screen `mcp-hangar pin` and `init` run on a first pin, which
  flags and refuses nothing (2.41.0);
- metric exemplars and OpenMetrics, which add no label (2.41.0);
- tracebacks redacted with the rest of a log record, records below the level
  dropped before redaction, SQLite connection reuse and the dispatch checkpoint
  fix (2.41.0);
- the group generations and discovery after a reload (2.40.0), and the SSE
  framing, `-32021` and progress relay fixes and `resources/read` answering
  `-32602` (2.40.1, 2.40.2);
- span status text and upstream output kept out of log lines above DEBUG
  (2.39.2).

No verdict was removed.

**The 2.39.0 review.** Every row was re-checked against the release
notes and the code of 2.37.1 through 2.39.0. What moved since the 2.37.0 review:

- `hangar_call` refuses a tool the flat projection withholds for its
  `x-mcp-header` annotations, from the `header_exposure` gate, or from
  `deferred_header_exposure` with `schema_unknown` when its schema is still
  unknown after the cold start; before, it served it (2.37.1);
- an annotated argument now reaches an HTTP upstream as an `Mcp-Param-*`
  header, under `warn` and with no block too, and the client refuses a call it
  will not mirror (2.38.0);
- an HTTP upstream on 2026-07-28 is started with `server/discover` and no
  `initialize`, holds no session and no standing `GET` stream, so Hangar
  receives no unprompted notification from it; `upstream_protocol: legacy`
  keeps the handshake (2.39.0).

Rows corrected for it: digest mismatch, the key-pinned upstream, projection
withdrawal, and
[what a refusal leaves since 2.24.0](#what-a-refusal-leaves-since-2240).

These change no verdict on this page:

- a group member started at config load or added over REST being projected
  (2.37.1, 2.39.0): a pin on it is checked, and its tools are no longer
  refused as `schema_unknown`, from the publish on, as the rows already say;
- the compose quickstart fix (2.37.1);
- `io.modelcontextprotocol/clientCapabilities` sent as `{}` on a modern
  request (2.39.0).

No verdict was removed.

**The 2.37.0 review.** Every row was re-checked against the release
notes of 2.36.0 through 2.37.0. What moved since the 2.35.0 review:

- a refusal says it is Hangar's: a gate's refusal, a `tool:invoke` denial, an
  L7 refusal, a command-bus rate limit and a key mismatch at dispatch start with
  `Refused by MCP Hangar (<gate>): <reason>. <next step>` and carry
  `io.mcp-hangar/toolFailure` in `_meta`, and those keys are removed from every
  result an upstream sends (2.36.0);
- a rate limit and a key mismatch at dispatch publish `ToolCallRefused`
  (2.36.0);
- over stdio a held call's wait ends after `approvals.stdio_wait_seconds`, and
  where that is shorter than `approval_timeout_seconds` the approval is
  recorded `expired` (2.36.0);
- a tool access policy set or removed at runtime reaches every caller whose
  effective policy was cached (2.36.2), and a reload deletes the stored tool
  access policies of a server the file removed, on storage no peer shares
  (2.36.7);
- a front door projects only the tools `tool_projection.flat` names, and a
  server registered over REST or by discovery declares no list (2.37.0).

Rows corrected for it: approval `expired`, tool access, the empty projection,
auth and the key-pinned upstream, and
[what a refusal leaves since 2.24.0](#what-a-refusal-leaves-since-2240).

These change no verdict on this page:

- the SEP-2243 headers `Mcp-Method` and `Mcp-Name` on requests to an upstream
  (2.37.0): they go out, set from the body Hangar sends, and the `Mcp-Param-*`
  row is about headers a client sends in;
- `_global` reserved as a server id, and the policy merge fixes no served path
  reaches (2.36.2);
- a tenant's server listings showing only the servers its calls may reach
  (2.36.2), which refuses nothing;
- a discovered server removed on storage no peer shares, and a returning one
  running its new definition (2.36.4);
- the file claiming the server, group and member rows it declares (2.36.5,
  2.36.6);
- the new product description (2.36.7, 2.36.8) and the OpenTelemetry floor
  (2.37.0).

No verdict was removed.

**The 2.35.0 review.** Every row was re-checked against the release
notes of 2.34.0 through 2.35.0. What moved since the 2.33.0 review:

- a tool the pins do not admit under `new_tools: withhold` is refused before a
  cold server starts, a group's `new_tools: withhold` withholds, and the REST
  tool routes show such a tool, and one withdrawn for every tenant, as its name,
  digests and `withheld: "withdrawn"` (2.34.2);
- a pin the loader cannot read holds its tool as drifted (2.34.2);
- a grant from `auth.role_assignments` is recorded against a reserved assigner,
  and a line removed from the file is revoked at the next boot (2.34.2).

Rows corrected for it: digest mismatch, the listed digest and auth.

These change no verdict on this page:

- the strict SSRF policy refusing `fc00::/7` and `100.64.0.0/10` (2.34.0), and the
  metadata hostname rule reading a trailing dot (2.34.2);
- `auth.opa.require_both`, with which OPA can only refuse more (2.34.2);
- `decide()` as the one read of an access decision (2.34.9);
- a reload removing only the servers the file owns (2.34.10);
- groups, members and tool access policies made over REST surviving a restart
  and reaching peers (2.35.0).

No verdict was removed.

**The 2.33.0 review.** Every row was re-checked against the release notes of
2.32.0 through 2.33.0. What moved since the 2.31.0 review:

- an upstream can be pinned by its key, with a new row (2.32.0), and from 2.32.1
  the pin is taken over the key as the certificate encodes it;
- a declared key issuance is recorded on the call (2.33.0);
- a built-in role grants what the running release defines, whatever a shared
  auth store's row says (2.32.1).

Rows corrected for it: the key-pinned upstream and auth, and a new row for a declared `kbs-attested` issuance.

These change no verdict on this page:

- the database guard against an older replica's plain row, the forget race and
  the auth-table race on first boot (2.32.1);
- the HTTP metrics' `mcp_server` label, now the server id (2.32.1);
- `server/discover` listing an authenticated front-door caller's surface
  (2.32.1).

No verdict was removed.

**The 2.31.0 review.** Every row below was re-checked against the
release notes and the code of 2.30.0 and 2.31.0. What moved since the 2.29.1
review: a tool that drifted from a `block` pin is withheld from every listing a
model reads, and its front-door call is answered like a call of a tool that
does not exist (2.30.0); a drift is published once when a catalogue first shows
it, with the periodic re-check off too (2.30.0); a tool under a `block` pin is
served with only the four fields its digest covers (2.30.0); and a held call
can be approved or denied with `mcp-hangar approvals`, as the declared stdio
principal (2.31.0); and an authenticated front-door caller is listed
`hangar_whoami` whatever its grants (2.31.0). Rows corrected for it: digest pin
passed, digest mismatch, the listed digest, approval `approved`, tool access,
the empty projection and projection withdrawal --
see
[what a record from before 2.30.0 lacks](#what-a-record-from-before-2300-lacks).
The digest pin row also left `title` out of the fields the digest does not
cover, a slip in the earlier reviews. Hot-load trust (2.30.0:
`hot_loading.trusted_namespaces`, the secrets allowlist,
`allow_force_unverified`, `is_official` renamed `is_published`), the
removal of `PolicyPushRejected` and the narrower
`hangar.shaping.mutation` events (2.31.0) change no verdict on this page. No
verdict was removed.

**The 2.29.1 review.** Every row was re-checked against the
release notes of 2.27.1 through 2.29.1. What moved since the 2.27.0 review:
a pin can be bound to the upstream it was taken from (2.28.0), a tool that
appears after the pins were taken can be withheld until it is pinned (2.28.0,
a new row), a pin check and the periodic re-check now read every page of a
paginated `tools/list` (2.28.0), an approval granted and then cancelled before
the call ran is recorded `cancelled` (2.28.0), and an enforced L7 refusal no
longer starts a cold server first (2.29.0). A misspelled `digest_enforcement`
or a malformed `tool_projection` block now refuses the configuration (2.29.1)
instead of running on the default mode. Rows corrected for it: digest pin
passed, digest mismatch, approval `approved` and `cancelled`, L7 Enforce, and
projection withdrawal. No verdict was removed.

**The 2.27.0 review.** Every row was re-checked against the code that release
ships. What moved since the 2.25.0 review is one row: a passed
SSRF check on an API-registered endpoint can now mean a private address inside
a network the deployment trusts (`ssrf.trusted_networks`), not only a public
one. 2.26.0 changed no verdict: refusing an API delete of a server the
configuration declares (`409 declared_in_config`) moves no record.

**The 2.25.0 review.** What moved since the 2.24.0 review: a pinned server's
catalogue is re-listed on an interval, so the digest rows no longer depend on a
restart to see unannounced drift; an approval that arrives after its call was
cancelled is recorded `cancelled`, not `approved`; an invalid tool access
policy refuses the configuration instead of being dropped; the actor of an auth
change is the authenticated caller, not the request body; and a SIEM export the
gateway cannot perform refuses startup instead of dropping records. Rows
corrected for it: digest mismatch, approval `approved` (and a new `cancelled`
row), tool access and auth -- see
[what a record from before 2.25.0 lacks](#what-a-record-from-before-2250-lacks).

**The 2.24.0 review.** What moved since the 2.22.0 review is the **audit** side: a
refused call now leaves an audit record of its own (`ToolCallRefused`, exported
as a `denied` tool invocation), a group call's record names the group, an
allowed call's record names the role that admitted it, and the front door's
flat `tools/call` now checks `tool:invoke`. Spans gained the L7 verdict and lost
the caller's own ids by default. Rows corrected for it: the listed digest (new),
approval `approved`, L7 Enforce, L7 Audit, any L7 verdict, the `Mcp-Param-*` selector, tool
access and auth -- see
[what a refusal leaves since 2.24.0](#what-a-refusal-leaves-since-2240). The
tool access row also named the wrong log line for a front-door denial, a slip
present since 2.22.0.
A record is only as good as the gateway that wrote it: read
[what a record from before 2.41.0 lacks](#what-a-record-from-before-2410-lacks)
before trusting an OTLP audit export, a tool access decision or the absence of
an L7 verdict from a 2.40.x or earlier gateway,
[what a record from before 2.30.0 lacks](#what-a-record-from-before-2300-lacks)
before trusting a listing or a drift record a 2.29.x or earlier gateway
produced,
[what a record from before 2.25.0 lacks](#what-a-record-from-before-2250-lacks)
before trusting anything a 2.24.x or earlier gateway produced,
[what a record from before 2.24.0 lacks](#what-a-record-from-before-2240-lacks)
before trusting an export a 2.23.x or earlier gateway produced, and
[the three rows that were weaker before 2.16.0](#three-rows-that-were-weaker-before-2160)
before reading anything a 2.15.0 or earlier gateway produced.

## The table

| Verdict | Establishes | Does not establish | Operator's side |
| --- | --- | --- | --- |
| **Digest pin passed** | the tool's `{name, description, inputSchema, outputSchema}` is byte-identical (RFC 8785 JCS) to the pinned one, or, for a pin of three digests (2.44.0), its `structure` (the name and both schemas), `description` and `annotations` each match. Since 2.28.0, when the pins carry `tool_projection.upstream` (written by `mcp-hangar pin --write`), also that the server's upstream is the one they were taken from: the origin of a remote endpoint, the image of a container, or the executable and a hash of the command line of a subprocess. Since 2.30.0, under `block`, also that no listing served the tool more than those four fields and Hangar's own (`digest`, `pinned_digest`), and since 2.44.0 its `annotations` where every `block` pin on the tool has three digests: the front door's `tools/list` on stdio and streamable HTTP, `server/discover`, `hangar_tools`, `hangar_details` and the REST server and tool routes all cut it through one allow-list (`tool_projection.PINNED_TOOL_FIELDS`, `ToolProjectionRegistry.served_definition`), for a pin on the server, on a group that owns it or for the caller's tenant. Since 2.43.0 a call through a group passed both the group's pin and the pin of the member it was routed to, where each declares one; before, the member's was read only when the group had none for the tool | the tool is safe; that `title`, `execution`, `icons` or `_meta` are unchanged -- no pin covers them -- or, under a single-digest pin, `annotations`. Since 2.30.0 a tool under a `block` pin is served without the fields its pins do not cover; without `annotations`, so a client reads the spec's defaults for the hints (`readOnlyHint: false`, `destructiveHint: true`) and `name` for the display name; under `warn` or `audit`, and for an unpinned tool, they are served as the upstream sent them; that the upstream *implements* the schema it declares; **that an empty-valued field is unchanged** — for a single digest, `None` / `""` / `{}` / `[]` are dropped before canonicalization (`digest_computation._is_meaningful`), so gaining `description: ""` or losing `outputSchema` to `{}` moves nothing; three digests tell `outputSchema: {}` from none, but not `description: ""` or `annotations: {}` from none; **that pins written without `upstream` say anything about which upstream served the tool** -- they check the definition only, so a pin block copied to another server passes there | pin provenance: since 2.18.0 `mcp-hangar pin --write` records what a server served at a moment nobody else witnessed, so *who ran it, and against which upstream* is the operator's to keep; who approved the digest -- since 2.28.0 the event log keeps a pin history (`ToolPinRecorded`, `ToolPinRevoked`, read with `mcp-hangar why --tool NAME`), and it records the approver of a pin written in the configuration as `config`, because the file carries no author |
| **`pin --check` clean** *(2.18.0)* | at the moment the command ran, every tool named in `tool_projection.pins` was served with the digest the file records — computed by the functions the gate compares with (`compute_tool_digest`, and since 2.44.0 `compute_three_digests` for a three-digest pin), so a clean check and a passing call agree by construction rather than by two implementations | that it still holds: an upstream can change between the check and the call, which is what the gate is for; anything about a tool printed as `skipped` -- since 2.42.0 one whose definition cannot be served is skipped, and the command exits 2; anything about a tool that is served and **not** pinned — `pins` is a subset by design and an unpinned tool is not drift; that the servers behave as their schemas say | which tools are pinned at all; running the check where it can fail loudly (exit 1) rather than only before a release |
| **Digest mismatch / unknown** | the contract moved, or was never pinned, or -- since 2.34.2 -- the pin could not be read: a pin that is not a digest is registered as 64 zeros, which nothing matches, so the definition need not have moved; such a record's `expected_digest` is all zeros and `invalid_config_digest_pin` names it at load; the record carries expected, observed, `enforcement`, `correlation_id`, `tenant_id`, and since 2.44.0 `refused` and `change`, which holds the class of the change (`upstream`, `structural`, `description_cue` or `description_plain`), its reason and the three digests of each side; a changed definition under a single-digest or unreadable pin has no class, and the reason is `legacy_pin` or `unreadable_pin`; for a three-digest pin `expected_digest` and `observed_digest` are one digest over the three; since 2.28.0 the `domain_event` log line also carries `expected_digest` and `observed_digest` (a tool with no pin has no `expected_digest`), and an upstream that differs from the one the pins were bound to is a mismatch whatever its tools say, with `expected_upstream` and `observed_upstream` on the event. Since 2.43.0 a call through a group is checked against the group's pin and the pin of the member it is routed to, each in the `digest_enforcement` mode of the scope that declares it, and either can refuse it. Since 2.25.0 a pinned READY server is re-listed every `tool_projection.pin_recheck_interval_s` (60 s by default), and the pass that first sees a drifted pin publishes one `DigestMismatchEvent` with `correlation_id` `pin_recheck` and logs `tool_digest_pin_drift_detected`, before anyone calls the tool. Since 2.30.0 the same one event and line follow any catalogue build that shows the drift -- at start, on `tools/list_changed`, after a reload -- with the re-check off too. Since 2.39.0 an HTTP upstream spoken to statelessly (`upstream_protocol: auto`, an upstream that names 2026-07-28) has no `GET` stream, so Hangar receives no `tools/list_changed` from it, and its drift is seen by the re-check or at the next start (`PinRecheckWorker.report_drift`, a projection change listener). Since 2.30.0, under `block`, a drifted tool is also withheld from every listing a model reads -- since 2.44.0 also one whose pin names another upstream, and not one whose plain description change the scope records (`description_changes: record`) -- the front door's `tools/list` on stdio and streamable HTTP, `server/discover` and `hangar_tools` -- with `notifications/tools/list_changed` sent when it goes and when it returns; `hangar_details` names it under `withheld_tools` with `reason: digest_drift`, `digest` and `pinned_digest` and without its description, and the REST tool routes show it as its name, digests, `withheld: "digest_drift"` and, since 2.44.0, `change_class` when the change has a class. A front-door call of it is answered `-32601`, like a tool that does not exist; `hangar_call` still refuses it with `ToolDigestMismatchError` | that the change is hostile; that a change classed `description_plain` is harmless -- the screen found no new cue in it, and the screen is a heuristic; whether the caller was served or refused — read `refused`, or on an event from before 2.44.0, which has none, `enforcement`, where `DigestEnforcement.BLOCK` is the only blocking value, and the only one that withholds; since 2.44.0 a `block` scope with `description_changes: record` serves a plain description change: under `warn` and `audit` the drifted tool stays listed, description and all; **that a front-door call of a withheld tool left a record** -- since 2.30.0 it is answered before the digest gate, so it publishes no `DigestMismatchEvent` and no `ToolCallRefused` -- its record is a `front_door_tool_call` line with `outcome=not_found` -- and the drift's record is the one event its catalogue build published; before 2.44.0, that a tool served by another upstream than its pins were bound to was withheld -- a listing compared the SHA-256 only, so such a tool stayed listed and was refused at the call; **that a missing event means no drift** -- unannounced drift is seen at most one interval plus the listing time after it happened, never with the interval at `0`, not while the server is `cold`, degraded or DEAD, and not while its listing fails (`pin_recheck_failed`); since 2.28.0 a paginated listing is read to its last page, at most 50 pages, and a walk cut short logs `tools_list_pagination_stopped`, so a tool beyond the cut is still unchecked | `block` vs `warn` -- since 2.30.0 also whether a drifted tool is listed at all; since 2.44.0 `description_changes`, for a plain description change; re-pinning (`mcp-hangar pin --write`) after reviewing the new definition at the upstream, which returns the tool; the `unknown` policy (`ALLOW_UNVERIFIED` returns valid and emits no event at all) |
| **Listed `digest` / `pinned_digest`** *(2.24.0)* | the tool as this listing returned it hashes to `digest` under `compute_tool_digest`, the function the gate uses for a single-digest pin; next to a three-digest pin (2.44.0) `digest` is one digest over the three, the form of `pinned_digest`; `pinned_digest`, when present, is the pin found for the id the caller named, then for the group member that served the listing -- on `hangar_tools` for the caller's tenant or all tenants, on `GET /api/tools` and `GET /api/mcp_servers/{id}/tools` the all-tenants pin only. A pair that differs is drift, read without the CLI (since 2.34.2, unless `pinned_digest` is 64 zeros, a pin the loader could not read) -- since 2.30.0 on `hangar_tools` only under `warn` or `audit`, or for a recorded plain description change, because a tool that drifted from a `block` pin is not listed there; it is in `hangar_details` `withheld_tools`, and on the REST routes as its name, `digest`, `pinned_digest` (when an all-tenants pin is on the server) and `withheld: "digest_drift"`, with no description or input schema. REST marks it `withheld` when it drifted from a `block` pin for any tenant, on the server or on a group that owns it (`drifted_for_any_tenant`) | that a call will be refused or served -- the gate decides at call time, and the upstream can change between the listing and the call; that the upstream serves this schema when the server has predefined tools -- the listing, and so the digest, is the schema the configuration declares; **that a missing `pinned_digest` means no pin** -- a pin a member inherits from a group that owns it is not shown, and a per-tenant pin is not shown on the REST routes, so a `withheld: "digest_drift"` entry there with no `pinned_digest` drifted from a group's or a tenant's pin; a `withheld: "withdrawn"` entry (since 2.34.2) says nothing about drift -- the tool is withdrawn for every tenant or not admitted by the pins, and usually has no pin to show; that a tool missing from `hangar_tools` is not served by the upstream -- since 2.30.0 it may be withheld for drift; that the listed definition is the upstream's whole definition -- since 2.30.0, under a `block` pin, it is the fields its pins cover; since 2.44.0, that a pair that agrees is served -- a tool whose pin names another upstream is `withheld` with equal digests; anything about a tool the caller cannot list, which carries neither field and is not named in `withheld_tools` | reading `pinned_digest` against `tool_projection.pins`, the file that is the pin's source |
| **Approval `approved`** | one principal (`decided_by`) resolved this `approval_id` before `expires_at`; at dispatch the state, the expiry and a hash of the **raw** arguments were re-checked (`ApprovalGateService.revalidate`). Since 2.31.0 the decision may have been made with `mcp-hangar approvals approve` against the approval store the gateway shares: `decided_by` is then the `auth.stdio.principal` declared in the configuration the command read, and the decision went through the same `ResolveApprovalHandler` as `POST /api/approvals/{id}/resolve`, with the same expiry, compare-and-swap and tenant scoping; the gateway holding the call publishes `ToolApprovalGranted` when its poll reads the record | that the approver saw the raw arguments — they saw a redacted copy, on the CLI too; **over the CLI, who decided, or that the gateway's own configuration declared them** -- the command presents no credential, and `--config` and `--db` are independent, so `decided_by` names the principal declared in whatever configuration it was given, and its `approval:resolve` check runs in the invoking process, never again in the gateway that reads the record; a CLI decision establishes write access to the approval store, which is also all a direct write to that file needs; that the approver was competent or authorized in any legal sense; that the call was dispatched — an approval granted and then overtaken by a cancel during the re-checks after the hold, or during the cold start, publishes `ToolApprovalGranted` (the human did approve) and is then moved to `cancelled` (since 2.28.0, next row); since 2.39.1 an approval after the batch's deadline, inside the approval window, is dispatched, because the hold does not count against the budget; an approval after a `fail_fast` cancel, a stop that abandoned the batch or, since 2.40.0, the client giving up on the request is refused and recorded `cancelled` (next row), on every instance and from the CLI, unless it reached the record a moment before the cancel -- then it answered `200` with `approved` where it was made (the CLI printed it approved) and the holder records it `cancelled`. Before 2.39.1 an approval after the deadline was refused as cancelled, and one resolved on another instance or with the CLI after any cancel answered `200`; that the approval covers a SEP-2322 retry of the call -- since 2.41.0 the retry passes the approval gate again; that the call then succeeded | who may resolve -- for the CLI, who can write the approval store, which the file's permissions decide; the roles under `auth.stdio.principal.roles` must hold `approval:resolve` (`provider-admin` or `admin`; `viewer`, the role `init` declares, is refused), even with auth off; channel delivery; hold timeout |
| **Approval `cancelled`** *(2.25.0)* | the held call's `hangar_call` batch was cancelled before an approval arrived, and the call did not run: the resolve answered `409` with `state: "cancelled"` (or, resolved on another instance, the holder recorded it), and the gate published `ToolApprovalCancelled` instead of `ToolApprovalGranted`. Since 2.28.0 a cancel that comes **after** the approval -- during the re-checks that follow the hold, or the cold start -- publishes `ToolApprovalGranted` first, then moves the record from approved to cancelled and publishes `ToolApprovalCancelled` with the reason "approved, then the call was cancelled before it ran", so the stream holds both events for one `approval_id` and the later one decides. `decided_by` and the event's `attempted_by` name who tried to approve it. Since 2.39.1 `fail_fast` or a stop that abandons the batch cancels a held call, and since 2.40.0 so does the client giving up on the request that carries it, on a front door's flat call and on `hangar_call` alike: over stdio its request timeout or `notifications/cancelled`; over streamable HTTP on the handshake era a `notifications/cancelled` an authenticated principal sends, found through the approval records on whichever replica it lands, when that principal's and tenant's pending calls with that request id are all of one request; on 2026-07-28 the closed request stream. The holder records the cancel the moment it happens: a record nobody had decided moves from pending to cancelled with the reason "the held call was cancelled before a decision; it did not run" and an empty `attempted_by`, and a later approval or denial, on any instance or from the CLI, is refused | that anyone let the call through -- nothing did; that anyone tried -- since 2.39.1 an empty `attempted_by` means nobody decided before the cancel; anything about a call whose batch deadline passed during the hold -- since 2.39.1 that cancels nothing, and the hold ends `approved`, `denied` or `expired`; that a client's cancel over streamable HTTP is always honoured -- one from a caller with no principal, or the anonymous one, is ignored and the hold goes on; before 2.40.0 no client cancel reached a hold, and a call granted before the client left still runs, once | a client or dashboard that reads every `409` as "already resolved" reading `state` instead |
| **Approval `expired` / `denied`** | the call was not dispatched through this gate. Since 2.36.0, over stdio, Hangar ends the wait itself after `approvals.stdio_wait_seconds` (default 50) and refuses the call with reason `approval_timeout`; where that is shorter than `approval_timeout_seconds` the record moves to `expired`, `ToolApprovalExpired` is published, and a later `mcp-hangar approvals approve` is refused. Since 2.39.1 a hold whose batch was cancelled before anyone answered is recorded `cancelled`, not `expired`, and since 2.40.0 so is one whose client gave up on the request | anything about whether it was attempted elsewhere; over stdio, that the approval's own `approval_timeout_seconds` ran out -- an `expired` record there may be the stdio wait | over stdio, `approvals.stdio_wait_seconds`, which bounds how long an approver has |
| **L7 egress `deny` (Enforce)** | the call was refused before reaching the upstream -- since 2.29.0 without starting a cold server first; before, a denied call spawned the server and left it READY -- and the refusal is recorded: `EgressPolicyEnforced` carries tool, server, `action`, reasons, `rule_kind`, `policy_id`, `correlation_id`, `identity_context`; `mcp_hangar_egress_policy_enforced_total{action,rule_kind}` counts it; a `batch_call_refused` warning carries the verdict as bounded fields (`l7_verdict`, `l7_mode`, `l7_rule_kind`, `l7_inspection_failed`, `policy_id`) rather than the reasons, since 2.24.0; and since 2.24.0 the call has an audit record, `ToolCallRefused`, with `hangar.l7.verdict`, `hangar.l7.mode`, `hangar.l7.rule_kind` and `hangar.l7.policy_id`. The argument rules read a retry's `inputResponses` since 2.42.0 and a `tasks/update`'s answers since 2.43.0; a refused update is answered `-32602` with `data.error_type: EgressPolicyDeniedError` and publishes `EgressPolicyEnforced` with `rule_kind` `arguments` | that traffic did not reach the destination by another path; that established connections were cut — they are not (conntrack, see [EGRESS_POLICY](../guides/EGRESS_POLICY.md)); that a refused `tasks/update` left an audit record -- it publishes no `ToolCallRefused` and no `batch_call_refused` line, only `EgressPolicyEnforced` and a `task_update_answers_refused` line at info; the reasons — they are on the event and the aggregate's `egress_policy_enforced` warning only, never on a span, the `batch_call_refused` line or the audit record. A deny because the arguments **could not be inspected** (`rule_kind` `arguments`) is still refused and still in `EgressPolicyEnforced`, but reads as a failure everywhere else: `batch_call_failed` at warning, a span that ends ERROR with `hangar.call.outcome=error`, and no `ToolCallRefused` | backstop flavour; pod restart after switching to `Enforce` |
| **L7 `deny` observed (Audit)** | the policy *would* have refused: `EgressPolicyViolationObserved` carries the same fields, with `would_be_action` in place of `action` and no `rule_kind`, and `mcp_hangar_egress_policy_violations_observed_total` counts it; since 2.24.0 the call's span reads `hangar.l7.verdict=audit_observed`. Since 2.42.0 this covers a retry's `inputResponses`, and since 2.43.0 a `tasks/update`'s answers | that anything was blocked — Audit falls through and the call proceeds | the decision to switch to `Enforce` |
| **Any L7 verdict** | which policy produced it: `policy_id` is a content hash of the compiled rules, carried by the verdict, by the refusals and by `EgressPolicySet` -- and since 2.24.0 by the call's span (`hangar.l7.policy_id`) and a refusal's audit record -- so a record and a policy change join on a value rather than on adjacent timestamps | that the *rules* are visible in the record — the id resolves to them only against a gateway still holding that policy (`GET /api/mcp_servers/{id}/l7_policy` returns `policyId`) | keeping the policy documents that ids were computed from |
| **L7 verdict by `Mcp-Param-*` selector** | the header matched a rule **and** the header was validated against the request body: only the front door binds a header for the policy, only one the called tool declares with `x-mcp-header`, only after re-running the SDK's check, and as the SDK decoded it (a `=?base64?...?=` sentinel included) | anything on a request where a header was not checked — `hangar_call` (it declares no header), a handshake-era request, a skipped or failed validation, a state that does not say validation ran: none of these headers reaches a selector, and the call falls through to the tool rules and the policy default ([ADR-025](../adr/ADR-025-header-selectors-must-not-match-unvalidated-headers.md)); the fall-through is visible as `rule_kind` `tool` and in the verdict reasons ("header rules not consulted", on the event), not in the absence of one. A checked header beside an unchecked one still decides, with that reason added | `headers.param_validation.required`, which refuses a modern-revision call carrying an `Mcp-Param-*` header that did not reach the selector rather than serving it; a handshake-era call is served with its headers ignored |
| **Tool access `denied`** | this caller cannot call this tool. Since 2.25.0 the policy behind it is the one written: a policy with an invalid field, or a list that is not a list, refuses the boot and the reload instead of being dropped or misread. Since 2.36.2 a policy set or removed at runtime reaches every caller whose effective policy was cached, a policy on `_global` or on a group included; before, such a caller could be decided against the previous policy until a reload or restart. Since 2.40.0 a stored policy cleared with `DELETE /api/auth/policies/{scope}/{target_id}` stops applying at once, on every running peer within the event tail's interval. Since 2.41.0 a policy stored over REST is stamped with the server it was set for (its upstream: a remote endpoint's origin or peer key, a container's image, a subprocess's command line) and applies only to that server; since 2.42.0 so is one stored for a group member, with the member's server, and one stored for a group the file declares only narrows the file's policy (`tap_stored_group_policy_narrowed`) | that the tool does not exist — **at the front door**, withdrawn, denied, unknown, -- since 2.30.0 -- drifted from a `block` pin and -- since 2.37.0 -- not named in its scope's `tool_projection.flat` are all `-32601`, deliberately (shown equals callable, [ADR-022](../adr/ADR-022-the-management-surface-is-what-the-caller-may-call.md)). On the batch surface the answer differs: `ToolAccessDeniedError`, "Tool not available for this mcp_server". **A front-door denial leaves no audit record**: it is answered before the executor runs, so there is no `ToolCallRefused` and no `batch_call_refused` for it; **that a policy stored over REST for a server the file removed is gone** -- since 2.36.7 a reload deletes it, and since 2.40.0 a REST delete or `hangar_unload` too, on storage no peer shares, but on PostgreSQL or a coordinated fleet the rows are kept. Before 2.41.0 a server declared again under that id took them over the file's lists; since 2.41.0 a server the file declares under it with another upstream is not governed by them (`tap_stored_policy_skipped_for_another_server`), and a row stored before 2.41.0, which names no server, only narrows the policy the file declares (`tap_stored_policy_unstamped_narrowed`). Since 2.43.0 a server created over REST or loaded with `hangar_load` is not governed by a row stamped for an earlier server either, while `GET /api/auth/policies/provider/{id}` can still show that row; a row that names no server still narrows it | reading the operator-side log, which carries the reason the client is not given. At the front door that is `front_door_tool_call` at info with `outcome=not_found` and `reason=not_projected` (`unknown` when no upstream holds the name); since 2.30.0 `not_projected` also covers a tool withheld for drift, which `hangar_details` `withheld_tools` names, and since 2.37.0 a tool its scope's `flat` does not name. On the batch surface — and at the front door for a tool denied between the listing and the call — it is `batch_call_refused` at warning, carrying `gate=tool_access` and `reason=tool_not_in_access_policy` (the per-gate `tool_access_denied` line is still written, at debug), and since 2.24.0 a `ToolCallRefused` audit record with the same gate and reason |
| **Empty projection (`{"tools": []}`)** | nothing about whether the caller is allowed anything | which of `no_identity` (a fail-closed deny), `nothing_discovered` (a replica whose warm-up has not finished or did not succeed) or `filtered` (the honest empty) produced it — indistinguishable from outside, classified only on the operator's side: in the log line and in the `reason` label of `mcp_hangar_empty_projection_total`; since 2.30.0 `filtered` does not separate a policy that allows nothing from a catalogue whose every tool the caller may call is withheld for drift from a `block` pin, and since 2.37.0 not from a `tool_projection.flat` that names none of them -- `flat: []`, or a server registered over REST or by discovery, which declares no list and projects nothing. Since 2.31.0, on a `front_door` gateway with auth on, an authenticated caller allowed no upstream tool is listed `hangar_whoami`, which needs no permission, so its empty projection reads as that one name rather than `[]`, and is still counted as empty -- the count is of upstream tools alone | reading that log line before treating `[]` as a policy result |
| **SSRF check passed** | the endpoint resolved to a permitted range at registration and, for an API-registered `remote` server, again at connect — `_SsrfGuardedTransport` re-resolves and pins per request. Since 2.27.0 a permitted range includes a private network listed in `ssrf.trusted_networks`, checked against the list in force at each connect, so a reload that narrows it refuses the next connection | that the endpoint is public -- with `ssrf.trusted_networks` set it may be any address in those networks, for every caller allowed to register a server; anything about `remote` endpoints declared in `config.yaml` ([ADR-021](../adr/ADR-021-config-file-endpoints-outside-the-ssrf-policy.md)) — the boot warning names each one, a hostname included (`ssrf_policy_not_applied_to_config_file_endpoint`), but it warns and does not refuse | knowing that moving an upstream into the config file drops both halves; how narrow `ssrf.trusted_networks` is -- a Kubernetes Service range holds the kube-apiserver's ClusterIP |
| **Auth `401` / `403`, `tool:invoke` denied** | the credential was not accepted, or the principal lacks the permission. A `tool:invoke` denial of a tool call is not an HTTP status: it is `Not authorized to invoke tool '<tool>': tool:invoke permission required` -- since 2.36.0 below a first line `Refused by MCP Hangar (authorization): tool_invoke_denied. See why: mcp-hangar why <event id>`, with `io.mcp-hangar/toolFailure` and `io.mcp-hangar/authorizationDenial` in `_meta` — a failed batch entry (`AuthorizationDenied`) on `hangar_call`, and since 2.24.0 a tool error (`isError`) on the front door's flat `tools/call` — and since 2.24.0 one `ToolCallRefused` with `gate=authorization` and reason `tool_invoke_denied` or `unauthenticated`. An allowed call's audit record carries `mcp.caller.roles` *(2.24.0)*: the role the allow decision matched, or `opa_policy`. Since 2.32.1 a built-in role grants what this gateway's own release defines, whatever the row a shared auth store holds for it says, and a custom role cannot take a built-in name. Since 2.42.0 a JWT that carries a `cnf` claim is refused with 401, because Hangar checks no proof of possession | over stdio, that anyone presented a credential — the principal is the one `auth.stdio.principal` declares, trusted because the process was spawned ([ADR-026](../adr/ADR-026-stdio-is-an-authenticated-transport.md)); what the matched role grants, or granted when the call was made; any role on a trace — `mcp.caller.roles` is on the audit record only, and absent with auth off | role mapping; the stdio declaration. Since 2.25.0 a key or role change is recorded against the principal that made it (`anonymous` with auth off); before, the request body named the actor; since 2.34.2 a grant applied from `auth.role_assignments`, and its revocation at boot when the line is gone, is recorded against the reserved assigner `config/auth.role_assignments`, which names the file, not who edited it |
| **Key-pinned upstream verified** *(2.32.0)* | the TLS connection that served the call ended at a key whose `SubjectPublicKeyInfo` hashes to a pin on the server's list (`tls.peer_identity.spki_sha256`), checked inside the handshake before the first request byte, under TLS 1.3, on every connection the transport makes: the first call, a retry, a reconnect, a pool replaced after `max_connection_age` and, on an upstream that runs the `initialize` handshake, the GET stream and, since 2.40.0, the `GET` that resumes a call whose SSE response closed before its answer, where a mismatch fails the call. Since 2.39.0 the first connection to a stateless upstream carries the `server/discover` probe and is checked the same way: a mismatch there refuses the cold start, and the start does not fall back to `initialize`. A served call's record carries `upstream_peer_spki`, the verified key; a refused one carries `observed_peer_spki`, the key the peer presented -- on a cold start a `ToolCallRefused`, exported `denied` with reason `upstream_peer_key_mismatch`; on a warm connection a `ToolInvocationFailed`, exported `error` with `failure_code: upstream_peer_key_mismatch`; since 2.36.0 the warm refusal also publishes a `ToolCallRefused` with `gate=upstream_key` under the same correlation id, which the audit exports skip, so it is exported once. `mcp_hangar_upstream_peer_key_connections_total{outcome}` counts the handshakes. Digest pins bound to `peer-key:<key_ref>` name the lineage, not the address. Since 2.32.1 the pin is taken over the key as the certificate encodes it, so the `openssl` pipeline gives the value compared | who controls the key, or how it came to be listed -- this is operator-declared trust: whoever holds `mcp_servers:peer_identity` or writes the configuration file can list a key they control, and with authentication off any API client can; anything a CA would say -- no chain and no hostname is checked; that a listed key was not stolen -- it is trusted until it leaves the list, and on each replica until that change reaches it; attestation of any kind -- a declared `kbs-attested` issuance is the next row, and it is a declaration; anything about a configuration-file server on a release before 2.32.0, which serves it as a plain one | the list and its rotation (add the next key, then remove the old one; a disjoint list under the same `key_ref` is refused); durable storage for lists set over the API; every replica on 2.32.0 or newer before the first declaration over the API, and one on 2.32.1 or newer for the database to refuse an older replica's plain write -- see [Key-Pinned Upstreams](../guides/KEY_PINNED_UPSTREAMS.md) |
| **Declared key issuance `kbs-attested`** *(2.33.0)* | everything the key-pinned row establishes, and that the server's configuration, at the time of the call, declared `tls.peer_identity.issuance: kbs-attested`: the call's record carries it as `declared_key_issuance` (JSON lines, LEEF, syslog, OTLP; CEF has no field for it). The operator registers such a server only with a core that lists the `declared_key_issuance` capability, and holds its pod to the rules of [ADR-031](../adr/ADR-031-a-kbs-attested-key-is-bound-to-code-identity-through-init-data.md): `spec.initData` copied byte for byte into the pod, `status.initDataDigests` of those bytes, a digest-pinned image, no `env` from a Secret, only `emptyDir` volumes, no mounted service-account token | that the declaration is true -- Hangar verifies no attestation, no Key Broker Service policy and no reference values; anything about an instance: the declaration is code identity, so any guest launched with the same init-data on hardware the reference values accept received the same key, including one the untrusted host or another platform launched, and such a clone can take over the server's address (ADR-030 §4(a) holds only against a pod with different init-data); that the guest is still in a verified state (Guarantee B) or that the key was not exfiltrated after release; that a key the KBS revoked is refused while it is still listed; that the agent policy in the init-data confines the guest -- the operator copies the document and never reads it; on Trustee's sample attester, that the init-data was checked at all | the whole binding, which Hangar cannot see: generate the key pair and upload only the private key, release it only against TEE evidence, an affirming appraisal and the whole init-data hash, carry an agent policy generated with `genpolicy` from `manager render`, name the `key_ref` in the init-data and keep secrets out of it, bind the hash `status.initDataDigests` reports, rotate forward, and limit who may create pods on a confidential runtime class, which narrows the cluster's share of who can obtain the key and nothing else -- see [Key-Pinned Upstreams, Attested keys](../guides/KEY_PINNED_UPSTREAMS.md#attested-keys) |
| **Capability drift** | `CapabilityViolationDetected` with `violation_type`, `violation_detail` and the `enforcement_action` taken (`alert` / `block` / `quarantine`) | that the drift was hostile | which action the mode maps to |
| **Tool withheld pending admission** *(2.28.0)* | with `tool_projection.new_tools: withhold` on a server that has pins, a tool that appeared after the pins were taken is not described on any surface -- the listings a model reads omit it, and since 2.34.2 the REST tool routes show only its name, digests and `withheld: "withdrawn"` -- and a call of it is refused like a withdrawn tool, since 2.34.2 also on a cold server before it is started; one `ToolAdmissionRequested` event names the server, the tool and the digest of the definition waiting to be approved, published when the tool appears in the server's catalogue | that a server with no pins is covered -- it has no baseline and withholds nothing; that a call of a withheld tool on a cold server published a `ToolAdmissionRequested` -- since 2.34.2 it is refused before the start, and the event waits until something else starts the server; that a name the upstream does not serve exists -- since 2.34.2 it is refused as withdrawn too, a misspelling included; on a gateway before 2.34.2, that a group's `new_tools: withhold` withheld anything -- it did not; that prompts and resources are covered -- they are not; that the default does anything -- `new_tools` is `allow` unless set; who approved a tool that was admitted, beyond the pin that admitted it (the pin ledger records the approver of a config pin as `config`) | pinning the tool to admit it (`mcp-hangar pin --write` or a pin in the config), for all tenants or the tenant that pinned it; reading `mcp-hangar why --tool NAME` for the history |
| **Projection withdrawal** | a tool was withheld, and why: `mcp_hangar_projection_withdrawals_total{reason}` — `invalid_x_mcp_header` or `header_exposure_withdraw`. Since 2.37.1 `hangar_call` refuses the same tool by the same verdict (`header_verdicts.withholding_verdict`): `ToolHeaderWithheldError`, a `batch_call_refused` line and a `ToolCallRefused` with gate `header_exposure` and that reason, or `header_exposure_refuse_boot`; a tool whose schema is still not in the catalogue after its cold start, under a block that withholds, is refused from gate `deferred_header_exposure` with reason `schema_unknown`. Since 2.42.0 a tool whose upstream definition cannot be served is withheld from every listing as well, in every enforcement mode: a `tool_definition_withheld` warning names the server, the tool and the error type, a front-door call is answered `-32601`, and `hangar_call` refuses it with `ToolDefinitionInvalidError`, a `batch_call_refused` line and a `ToolCallRefused` with gate `definition` or `deferred_definition` and reason `definition_invalid`. Since 2.38.0 the HTTP client judges the schema it mirrors from by the same rule and sends nothing for such a tool (`ParamHeaderRefusedError`) | that the upstream stopped offering it — the definition is still served byte-identical upstream, only the projection dropped it; that a `header_exposure_warn` sample was withheld — `warn` counts the tool and still serves it, and since 2.38.0 sends each annotated argument to an HTTP upstream in an `Mcp-Param-*` header, where every proxy on the path can read it; how many calls were refused -- the counter counts a tool once per schema version and block, and `schema_unknown` and `definition_invalid` not at all; that a `hangar_call` refusal reads as Hangar's -- these gates are hidden, so the refusal carries no `Refused by MCP Hangar` line and no `io.mcp-hangar/toolFailure`; on a gateway before 2.37.1, that `hangar_call` refused the tool -- it served it; anything about a tool withheld for drift from a `block` pin (2.30.0), which this counter does not count -- read `withheld_tools` and the digest mismatch row | `on_violation`, whose default `warn` serves the tool and, since 2.38.0, mirrors its annotated arguments into request headers; `deny_annotated` with `withdraw` to keep an argument out of them |

## What a refusal looks like since 2.22.0

Nothing a verdict *establishes* changed here. What changed is where the record
is, which matters to anyone holding an export or a saved query.

**One line per refusal.** Every gate that refuses a call now logs
`batch_call_refused` at warning, carrying the `gate` that refused and its bounded
`reason`
([mcp-hangar#1557](https://github.com/mcp-hangar/mcp-hangar/issues/1557)). Before
2.22.0 each gate wrote its own line under its own name -- `tool_access_denied`,
`tool_withdrawn_rejected`, `tool_digest_pin_rejected`,
`tool_digest_pin_unresolvable` -- at info. Those four are still written, at
debug, so a saved query keyed on one of them **silently returns nothing against a
2.22.0 gateway**, and against an earlier one `batch_call_refused` is absent for
everything except the two L7 refusals. 2.24.0 narrowed the line again -- see
below.

**A refusal is no longer an error trace.** The span a refused call leaves ends
UNSET rather than ERROR, and carries `hangar.call.outcome=deny`,
`hangar.refusal.gate` and `hangar.refusal.reason`
([mcp-hangar#1556](https://github.com/mcp-hangar/mcp-hangar/issues/1556)). So
**counting ERROR spans no longer counts refusals**, in either direction: an
export from 2.21.x or earlier has refusals mixed into its error traces, and one
from 2.22.0 does not. The bounded `error.type` still names what refused on both.
One exception since 2.24.0: an L7 deny because the arguments could not be
inspected ends ERROR, with `hangar.call.outcome=error`, because the evaluator
broke.

## What a refusal leaves since 2.24.0

**An audit record.** A refused call now publishes one `ToolCallRefused`
([mcp-hangar#1619](https://github.com/mcp-hangar/mcp-hangar/pull/1619)): a batch
gate that says `deny` (the tenant budget included, when its slot is taken after
the gates), a `tool:invoke` denial (`gate=authorization`), and an L7 `deny` or
`require_approval` at dispatch. Since 2.36.0 also a command-bus rate limit
(`gate=rate_limit`) and a key mismatch at dispatch (`gate=upstream_key`); the
second is exported from its `ToolInvocationFailed`, not again from this event. The OTLP audit exporter writes it as
`tool_invocation` with `mcp.tool.status=denied`, the caller and tenant fields,
and `hangar.gate.name` and `hangar.gate.reason`, or the `hangar.l7.*` fields;
CEF, LEEF, JSON lines and syslog write it as `ToolInvocationDenied` (event id
`103` in CEF, LEEF and syslog).
It carries codes only, never the refusal's text. Three things it does **not**
establish, all of the same form -- the absence of a record:

- **Not every refusal has one.** A front-door `-32601` (since 2.37.0 also for a
  tool `tool_projection.flat` does not name), a suspended session and
  a refused `Mcp-Param-*` header are answered before the executor runs, a gate
  that broke rather than refused is not a refusal, and an inspection-failed L7
  deny is not either. On the front door, its `front_door_tool_call` line is the
  record of the first three. Since 2.38.0 a call the HTTP client will not send
  with its `Mcp-Param-*` headers (`ParamHeaderRefusedError`, a mirrored header
  that would replace one the client already sends among them) is not either:
  its record is a `batch_call_failed` line at debug with the `reason`, and
  it publishes no `ToolCallRefused` and no `ToolInvocationFailed`. In
  2.41.0 a front-door retry that carried `inputResponses` to a server an L7
  policy governs was refused before the executor too, with
  `reason=input_responses_uninspected` and no `EgressPolicyEnforced`. Since
  2.42.0 the L7 rules read the answers, so such a retry is refused only by an
  ordinary L7 deny at dispatch, which publishes `ToolCallRefused`. A retry whose
  `requestState` is not the caller's is answered `-32602` with only that line
  (`outcome=rejected`), and one the SDK's sealing check refuses never reaches
  the handler that writes it.
- **The publish is best-effort.** One that fails is logged as
  `tool_call_refused_not_published` and the call is still refused.
- **Both exports are opt-in.** The OTLP audit record is written only when an
  OTLP endpoint is set explicitly (`OTEL_EXPORTER_OTLP_ENDPOINT` or
  `observability.tracing.otlp_endpoint`) and `MCP_AUDIT_EXPORT_ENABLED` has not
  turned it off; the compliance formats only when `MCP_COMPLIANCE_FORMAT` is
  set. Before 2.41.0 the OTLP audit record was not written at all with
  opentelemetry 1.46 installed (next section).

**Since 2.36.0 a refusal says it is Hangar's.** Its first line is
`Refused by MCP Hangar (<gate>): <reason>. <next step>`, and its `_meta` carries
`io.mcp-hangar/toolFailure` (with `io.mcp-hangar/authorizationDenial` on a
`tool:invoke` denial or a denied approval). Hangar removes both keys from every
result an upstream sends, so a result that carries them is Hangar's refusal,
not an upstream's text. The key carries a class, a code and a correlation id, never the
gate's own message, which follows on the next line and is not for a client to
parse.

**A group call's record names the group.** `mcp.server.id` on a
`tool_invocation` record is the target the caller named, and the member that
served it is `hangar.route.backend`
([mcp-hangar#1620](https://github.com/mcp-hangar/mcp-hangar/pull/1620)) -- the
names spans use. A record persisted before the change replays with the member in
both.

**Roles are on the record, not the trace.** `mcp.caller.roles` is the role the
`tool:invoke` decision matched
([mcp-hangar#1621](https://github.com/mcp-hangar/mcp-hangar/pull/1621)), and no
code path can put it on a span
([mcp-hangar#1630](https://github.com/mcp-hangar/mcp-hangar/pull/1630)). Spans
also stopped carrying the caller's user, agent and session ids by default
([mcp-hangar#1584](https://github.com/mcp-hangar/mcp-hangar/pull/1584)): they
are set only with `observability.tracing.caller_ids: true` or
`MCP_TRACING_CALLER_IDS=true`. So **a 2.24.0 trace does not say who called**
unless the operator opted in; the audit record does.

**The log line carries no gate's text.** A gate refusal's `batch_call_refused`
lost its `error` field, the message the caller is told, which some gates fill
with text they do not bound
([mcp-hangar#1589](https://github.com/mcp-hangar/mcp-hangar/pull/1589)); an L7
refusal's line keeps `error`, the fixed caller-facing message, and carries the
verdict's bounded fields in place of the policy's reasons ([mcp-hangar#1596](https://github.com/mcp-hangar/mcp-hangar/pull/1596));
and a tenant-budget refusal after the gates is now logged at all, as
`gate=tenant_budget`
([mcp-hangar#1632](https://github.com/mcp-hangar/mcp-hangar/pull/1632)). A call
that reaches its gates after the batch's budget ran out reads `batch_timeout`
from the `global_timeout` gate every time; before, it could read `cancelled`
depending on thread timing
([mcp-hangar#1591](https://github.com/mcp-hangar/mcp-hangar/pull/1591)).

**The trace shows the L7 verdict and the route.** `batch.call.<tool>` carries
`hangar.l7.verdict` (`allow`, `audit_observed`, `deny`, `require_approval`,
`approval_honored`) with the mode, rule kind and policy id, and the route:
`hangar.route.backend`, the member a group call went to, and
`hangar.route.reason`
([mcp-hangar#1595](https://github.com/mcp-hangar/mcp-hangar/pull/1595)). An L7
refusal is marked `hangar.call.outcome=deny` with those fields, not with
`hangar.refusal.gate`, which names a batch gate.

## What a record from before 2.44.0 lacks

A record from a 2.43.x or earlier gateway has the older behaviour, whatever the
rows above now say.

**A mismatch event does not say what changed or whether the call ran.** It has
no `change` and no `refused`; read `enforcement` for the second
([mcp-hangar#2446](https://github.com/mcp-hangar/mcp-hangar/pull/2446)).

**A refused task result does not establish that its scope blocks.** The result
of a pinned task was refused after any change to the tool, under `warn` and
`audit` too, and the result of a task created through a group with a pin was
refused always
([mcp-hangar#2446](https://github.com/mcp-hangar/mcp-hangar/pull/2446)).

**A pinned tool may have come from another upstream than its pin names.** Such
a tool stayed in the listings, and the re-check did not report it. Only a call
of it was refused and recorded.

**An error message may hold the server's output.** The error of a failed start
or a lost process could carry the server's stderr, credentials included, into
the answer and the stored event
([mcp-hangar#2479](https://github.com/mcp-hangar/mcp-hangar/pull/2479)). An
event stored before the change still holds it.

## What a record from before 2.43.0 lacks

The same rule again: a record from a 2.42.x or earlier gateway has the older
behaviour, whatever the rows above now say.

**A `success` does not establish that the tool completed.** A call the upstream
answered with a request for input (a SEP-2322 `InputRequiredResult`) was recorded
as a success in the metric, the event and every audit export, and `hangar_call`
returned it as one
([mcp-hangar#2431](https://github.com/mcp-hangar/mcp-hangar/pull/2431),
[mcp-hangar#2429](https://github.com/mcp-hangar/mcp-hangar/pull/2429)). An event
stored before the change still reads `success`.

**A call served through a group does not establish that the tool matched the
member's pin.** The member's pin was read only when the group had none for the
tool, and then in the group's mode
([mcp-hangar#2460](https://github.com/mcp-hangar/mcp-hangar/pull/2460)).

**A served tool may have been meant to be withdrawn.** A withdrawal list written
as a string or a mapping, or an element that was not a name, was skipped without
a log line, and `mcp-hangar config check` reported OK
([mcp-hangar#2434](https://github.com/mcp-hangar/mcp-hangar/pull/2434)).

**Before 2.42.0, an accepted JWT may have been bound to a key.** A token with a
`cnf` claim was accepted as a plain Bearer token, with no proof of possession
checked
([mcp-hangar#2403](https://github.com/mcp-hangar/mcp-hangar/pull/2403)). A
quoted boolean in `auth`, such as `allow_anonymous: "false"`, read as true
([mcp-hangar#2401](https://github.com/mcp-hangar/mcp-hangar/pull/2401)).

## What a record from before 2.41.0 lacks

The same rule again: a record from a 2.40.x or earlier gateway has the older
behaviour, whatever the rows above now say.

**An OTLP audit export may be empty without saying so.** opentelemetry 1.46
moved the logs signal's modules, and Hangar's import of the old names failed
as a whole, so on a gateway that resolved that release the audit records went
to the structured log instead of the collector, with one
`audit_log_export_sdk_not_installed` line at info. A fresh install of
`mcp-hangar[opentelemetry]` resolved it. Fixed in 2.41.0
([mcp-hangar#2360](https://github.com/mcp-hangar/mcp-hangar/issues/2360)).

**A tool access decision may be an earlier server's policy.** A policy stored
over REST was keyed by scope and id only, so at startup and at reload it went
over the lists the file declares for whichever server then held the id
([mcp-hangar#2338](https://github.com/mcp-hangar/mcp-hangar/pull/2338)).

**A missing L7 verdict does not establish that the server had no policy.** A
server a reload dropped and declared again, or declared over a stored row,
started without the L7 policy its row held, while a restart on the same file
read it ([mcp-hangar#2332](https://github.com/mcp-hangar/mcp-hangar/issues/2332)).

## What a record from before 2.30.0 lacks

The same rule again: a listing, a transcript or an export from a 2.29.x or
earlier gateway has the older behaviour, whatever the rows above now say.

**A refused call does not establish that the model never read the drifted
tool.** A tool that drifted from a `block` pin was refused when called, but
the front door's `tools/list` and `hangar_tools` still listed it with the
upstream's new description, on every listing
([mcp-hangar#1920](https://github.com/mcp-hangar/mcp-hangar/pull/1920)). A model
behind such a gateway may have read text the pin was there to keep out.

**A pinned tool's metadata was the upstream's.** Its `title`, `annotations`,
`execution`, `icons` and `_meta` were served as the upstream sent them under a
matching digest, so a hint a client acted on -- `readOnlyHint: true` skipping a
confirmation, say -- may have been added after the pin was taken.

**Drift records are counted differently.** A front-door call of a drifted tool
reached the digest gate, so each call left a `DigestMismatchEvent`, a
`ToolCallRefused` and a `batch_call_refused` line; since 2.30.0 it is answered
`-32601` and leaves only the `front_door_tool_call` line with
`outcome=not_found` that any name the caller cannot call leaves, and the drift
is recorded once. A count of mismatch events per call from an older gateway is not comparable with one from
a newer one. With `pin_recheck_interval_s: 0`, a drift was on record only when
someone called the tool.

**Before 2.31.0, an `expired` approval on a stdio gateway says nothing about
what an approver would have decided.** Nobody could decide it: a stdio gateway
serves no REST API, and nothing else resolved a held call, so a call on an
`approval_list` there could only time out
([mcp-hangar#1929](https://github.com/mcp-hangar/mcp-hangar/pull/1929)). A
2.30.x stdio gateway's record has this gap too.

## What a record from before 2.25.0 lacks

The same rule again: an export from a 2.24.x or earlier gateway has the older
behaviour, whatever the rows above now say.

**An `approved` record does not establish that the call could run.** An
approval that arrived after its call's batch deadline was accepted with `200`,
recorded `approved` and published as `ToolApprovalGranted` with the approver in
`decided_by`, although the call was never dispatched
([mcp-hangar#1702](https://github.com/mcp-hangar/mcp-hangar/issues/1702)).

**An auth event does not establish who made the change.** `created_by`,
`revoked_by`, `assigned_by` and `updated_by` came from the request body and
defaulted to `"system"`, so an admin could mint a key or grant a role and have
the event, the log line and the response name someone else
([mcp-hangar#1649](https://github.com/mcp-hangar/mcp-hangar/issues/1649)).

**A gateway that booted may have had no policy for a scope.** A `tools:` or
`access:` policy with one invalid field was dropped with an
`invalid_tools_access_config` warning, and a list written as a string was read
as its characters -- `deny_list: add` allowed `add`
([mcp-hangar#1648](https://github.com/mcp-hangar/mcp-hangar/issues/1648),
[mcp-hangar#1718](https://github.com/mcp-hangar/mcp-hangar/issues/1718)). A tool
call it served is not evidence that the written policy allowed it; read its
boot log for that warning.

**A pin did not see unannounced drift.** The catalogue a pin was checked against
was refreshed only at start and on `tools/list_changed`, so a passing pin there
says the tool matched what the server served when it last started
([mcp-hangar#1693](https://github.com/mcp-hangar/mcp-hangar/issues/1693)).

**A pin did not see a tool beyond the first page.** An upstream that paginated
`tools/list` was read to its first page only, so a tool on a later page was not
listed, not pinned, not checked for drift (the periodic re-check included) and
could not be called through Hangar. Fixed in 2.28.0
([mcp-hangar#1874](https://github.com/mcp-hangar/mcp-hangar/pull/1874)).

**A SIEM export may be missing records without saying so.** An unknown
`MCP_COMPLIANCE_FORMAT` started the gateway with no export, and a record that
could not be written was dropped with an error log line and no metric
([mcp-hangar#1701](https://github.com/mcp-hangar/mcp-hangar/issues/1701)). Since
2.25.0 the first refuses startup and the second is counted in
`mcp_hangar_compliance_export_failures_total`.

## What a record from before 2.24.0 lacks

The same rule as the next section: a record does not improve when the code
does. An export from a 2.23.x or earlier gateway has the older behaviour.

**A refusal is in no audit export.** The OTLP audit exporter and the compliance
formats wrote successes and upstream failures only. A refusal appeared in the
log and, for some, as a domain event of its own -- `EgressPolicyEnforced`,
`ToolApprovalDenied`, `AuthorizationDenied` -- which neither exported. Its
absence from an export is not evidence that nothing was refused.

**A group call's record names the member**, not the group, and **no record names
a role**: `mcp.caller.roles` was defined and never written.

**A front-door call did not establish `tool:invoke`.** The flat `tools/call`
never checked it, so with auth on a principal without it -- one holding only
`viewer`, for example -- was served what `hangar_call` refused it
([mcp-hangar#1623](https://github.com/mcp-hangar/mcp-hangar/pull/1623)).

**A header verdict on `hangar_call` did not establish validation.** Every
`Mcp-Param-*` header on a modern request was handed to the policy as validated,
including on `hangar_call`, where nothing checks it against the body, and a
header mapping that did not state validation was read as validated
([mcp-hangar#1598](https://github.com/mcp-hangar/mcp-hangar/pull/1598),
[mcp-hangar#1601](https://github.com/mcp-hangar/mcp-hangar/pull/1601)). An
earlier gateway's `rule_kind=header` verdict on `hangar_call` says a header
matched, and nothing about whether the header was true.

**Spans carried the caller's ids by default** -- `mcp.caller.id`, `mcp.user.id`,
`mcp.agent.id` and `mcp.session.id` on every authenticated call -- and **no span
named the L7 verdict or the member a group call went to**.

## Three rows that were weaker before 2.16.0

This page was drafted against 2.15.0, where three of its rows read worse. They
are kept here because a record does not improve when the code does: anyone
holding an export from a 2.15.0 or earlier gateway -- or still running one --
has the older behaviour, whatever this page says about the current release.

**An enforced deny left almost no record.** Audit mode — the mode that by
definition changes nothing — emitted an event, a warning and a metric, while
Enforce mode emitted a `debug`-level line carrying the generic caller-facing
message, with the reason the policy computed left in `.details` where only the
REST middleware looked. Fixed in
[mcp-hangar#1128](https://github.com/mcp-hangar/mcp-hangar/pull/1136): a refusal
now publishes `EgressPolicyEnforced`, increments its own counter and logs at
warning, **since 2.16.0**. **A refusal by an earlier gateway is in no event
stream at all** — its absence from an export is not evidence that nothing was
refused.

**No verdict named its policy.** `PolicyEvaluationResult.policy_id` was
documented as "the policy that made the decision (for audit)" and was never set
by anything; the nearest answer was a timestamp join against `EgressPolicySet`,
which is a reconstruction rather than a record. Fixed in
[mcp-hangar#1129](https://github.com/mcp-hangar/mcp-hangar/pull/1135), released
in 2.16.0: every L7 verdict carries a content hash of the rules that produced it,
and the unfilled field is gone. **A verdict from an earlier gateway names no
policy**, and the timestamp join is the only reconstruction available for it.

**The approval copy leaked a nested secret.** Argument redaction matched
sensitive key names at the top level only, so `{"config": {"password": …}}` — and
the same key inside a list of records — was persisted and served verbatim to
every `approval:read` holder. Fixed in
[mcp-hangar#1130](https://github.com/mcp-hangar/mcp-hangar/pull/1134), released
in 2.16.0. **An approval record written by an earlier gateway may contain a
secret**, and the integrity hash is unaffected either way: it is computed over
the raw arguments by design.

## How to read a record you did not produce

1. **Find the reason, not only the outcome.** Every verdict above carries one.
   A record with an outcome and no reason is a log line, not a verdict.
2. **Find the rule.** For an L7 verdict that is `policy_id`; for a digest verdict
   the pinned digest; for tool access the policy scope in the operator-side log.
3. **Read the middle column before concluding anything.** Most of the wrong
   conclusions available here are of the form "it did not happen because I have
   no record of it" — and the middle column is where this page says which records
   do not exist.

## References

- [ADR-013 — egress policy enforcement model](../adr/ADR-013-egress-policy-enforcement-model.md)
- [ADR-025 — a header selector must not match an unvalidated header](../adr/ADR-025-header-selectors-must-not-match-unvalidated-headers.md)
- [operations/COMPLIANCE_POSTURE.md](../operations/COMPLIANCE_POSTURE.md) — the same shape at the certification layer
- [operations/COMPLIANCE.md](../operations/COMPLIANCE.md) — SIEM export formats
- [security/OWASP_MCP_TOP_10_COVERAGE.md](./OWASP_MCP_TOP_10_COVERAGE.md) — the same controls, per OWASP category
