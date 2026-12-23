# ADR-032: Configuration Is One Typed Model, and 3.0.0 Refuses What It Cannot Read

**Status:** Accepted
**Date:** 2026-12-12
**Authors:** MCP Hangar Team

## Context

The configuration family of defects keeps recurring: a setting is accepted and not applied, or it is applied differently from what the schema says. Epic mcp-hangar/mcp-hangar#1764 counts it as the one structural defect class that grew through 2026: 3% of fixes in late July, 18% in October. Each defect was fixed on its own, with its own patch and test:

- mcp-hangar/mcp-hangar#1658: subprocess `args:` dropped;
- #1654: `oidc.clock_skew_leeway_seconds` never parsed;
- #1684: `retry_status_codes` ignored;
- #1686: a per-server `health_check_interval_s` did nothing;
- #1741: a `tools` value that is neither a mapping nor a list skipped;
- #1773: a tool policy block with unknown keys booted with no policy, and `config check` said OK.

The fixes closed the issues. They did not change the cause.

### What core 2.41.0 does

This section describes the published 2.41.0 wheel.

**The key lists.** `server/config_schema.py` (426 lines) checks key names against hand-maintained lists:

- the top-level sections and their direct child keys (`SECTIONS`);
- the keys of an `mcp_servers.<id>` spec (`SERVER_SPEC_KEYS`);
- the keys of the policy blocks under `tools`, `access.<kind>`, `tool_access.member.<tenant>` and group members (`POLICY_KEYS`);
- the keys of a scope's `tool_projection` block and its `tenant_overrides` (`TOOL_PROJECTION_SCOPE_KEYS`, `TOOL_PROJECTION_TENANT_KEYS`);
- a few removed keys, each named with the reason it is gone.

Everything else is unchecked. The module's docstring gives the reason: the deeper keys "live in ~20 modules with no single registry, and a schema hand-copied from twenty readers is a second source of truth that drifts". A drifted list refuses a valid configuration, and that has happened twice: #1167 and #1664 refused keys the loader reads. Some lists are copied twice: `domain/model/mcp_server_config.py` keeps its own `_POLICY_KEYS`. A test now reads the loader's source to keep the lists in step (#1834).

**Strictness.** An unknown key from those lists logs `unknown_config_key` and the gateway starts. `HANGAR_CONFIG_STRICT=1` refuses instead. The docstring (L37-42) promises `reject` "from 3.0.0".

Some readers refuse on their own, whatever the strict setting:

- the policy-block parser refuses an unknown key (#1773);
- `auth` parsing refuses several invalid shapes and values;
- `tool_projection` refuses a non-mapping `pins` block or an unknown `digest_enforcement`;
- the `HangarConfig` builder's `build()` refuses any unknown key.

An unknown key inside a `tool_projection` block only warns.

**`mcp-hangar config check`** is always strict about the key lists. Since #1733 it also runs a subset of the boot's value checks: the process-wide sections, `pin_recheck_interval_s`, `max_consecutive_failures` and the build of the `mcp_servers` section. It does not run the `auth` parser, and it does not resolve `${VAR}`. A value a reader warns about and replaces with a default is not reported.

**The readers.** `server/config.py` is 2,773 lines with 120 `.get(` calls. Every section reader takes a plain `dict` and decides its own defaults, types and errors. A string where a boolean belongs is read by whatever test the reader applies. pydantic v2 (`>=2.12.0`) is a declared dependency, imported by two modules: `tasks_wire.py` and `fastmcp_server/input_required_relay.py`.

### Where the load paths diverge

The file, reload and `bootstrap(config_dict=...)` paths share one function, `prepare_config`. It resolves `${VAR}` once over the whole document, then runs the key check with its strict mode (#1415, #1421). The `HangarConfig` builder runs the same key check in `build()`, and refuses. The other ways a server enters the gateway each read it their own way:

- REST create and update;
- restoring a REST-created server from the durable store;
- hot loading;
- discovery.

REST create and update (`server/api/mcp_servers.py`) pick named fields out of the JSON body. Any other body key is neither applied nor refused. `create_mcp_server` documents `volumes`, `network` and `read_only` in its docstring and does not pass them to the command.

### Secrets

`GET /config` and `GET /config/diff` redact in two passes (`_sanitize`, `server/api/config.py`):

- they drop a top-level key whose name contains `secret`, `key`, `token` or `password`;
- they run `redact_arguments` (`domain/security/argument_redaction.py`) over everything else. It redacts nested keys whose name contains `password`, `token`, `secret`, `key`, `auth` or `credential`, and values that look like credentials.

Each pass guesses from a name or a shape. The reader that consumes the value knows whether it is a secret. Until #2029, every `env` value under `mcp_servers` was served verbatim by `GET /config`.

## Decision

### 1. One typed model of the whole document

The configuration document is one pydantic v2 model:

- **Strict.** Every sub-model sets `extra="forbid"`.
- **Frozen.** The instance cannot be changed after it is built.
- **Whole.** It covers every section, down to the leaves.
- **Built once per load,** by one function.
- **The only input.** Every reader takes the model or one of its sub-models, never the `dict`.

A section whose children are an open-ended map, such as server ids, tenant ids or role assignments, is typed as a map from a free key to a strict model. The keys are free; the values are not.

**Plugin blocks.** A block that belongs to a plugin, such as an approval delivery channel or a discovery source type, is typed by a sub-model the plugin registers through its entry point. Core wraps that sub-model so that it forbids extra keys whatever the plugin declares. In 2.x, a block of a plugin that registers none is passed to the plugin with a warning. In 3.0.0 it is refused. A key under `approvals` is a channel's block when the configured channel names it; any other unknown key there is refused (§5). The block of a channel that is unknown, or whose plugin fails to load, is not checked. Such a channel, or one whose plugin fails to build it, degrades with a warning in every release, as Decision 5 of [ADR-016](ADR-016-approval-resolution-chokepoint.md) (approval resolution) requires.

The model is the single list of keys and types. The key lists in `config_schema.py` and `_POLICY_KEYS` are derived from it or deleted. A key no reader declares therefore cannot be accepted, and a key a reader declares cannot be refused.

**How 2.x builds it.** In 2.x the model is built leniently. A problem that §4 lets through is recorded with its path, and the model holds whatever value the 2.41.0 reader would have used. An unknown key is left out. A value that reader accepted is kept as it read it. A reader's default is used only where that reader used its default. The readers still receive only the model. There is never a fallback to the `dict`.

### 2. Every path builds the same model

These paths build the model:

- the file loader;
- reload;
- `bootstrap(config_dict=...)`;
- the `HangarConfig` builder;
- `mcp-hangar config check`;
- restore from the durable store;
- hot loading;
- discovery;
- REST create and update.

**REST.** REST create and update validate their body against the server-spec model, restricted to the fields REST applies in 2.41.0. A body key outside that set is treated as an unknown key under §4. It is never dropped silently.

- **The three unapplied fields.** `volumes`, `network` and `read_only` are such keys until a later change applies them.
- **A policy REST does not apply is refused.** A body key that REST does not apply and that names a §5 block of a server, such as `tools`, `access`, `tool_projection` or `auth`, refuses already in 2.x. Answering success would tell the caller that a control is in force when it is not.
- **New REST fields need a permission decision.** A field added to what REST accepts gets its own permission decision, as `mcp_servers:local_launch` and `mcp_servers:peer_identity` did.

**Interpolation.** Only an operator-written document is interpolated: the file, reload, `config_dict` and the builder. A REST body, a record restored from the store, a spec found by discovery and a hot-loaded spec are taken literally, so `${...}` in them is plain text. An unknown key in any of them is handled as an unknown key under §4. A caller of the API never reads the gateway's environment through a value it supplied.

**The model decides shape, not trust.** What depends on the path stays with the path:

- [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md): an endpoint in an operator-written document stays outside the SSRF policy, and an API endpoint stays inside it;
- the permission checks of the REST routes;
- [ADR-030](ADR-030-an-upstream-is-pinned-by-its-key-at-the-connection.md)'s peer identity and its permission.

### 3. Validation covers values, and every error names its path

The model checks:

- types;
- ranges;
- enumerations;
- cross-field rules, for example that a `mode` has the fields it needs.

Every error names the dotted path from the document root, for example `mcp_servers.m.tools.allow`.

**Coercion is strict.** A value of the wrong YAML type is invalid. An interpolated value is a string. From 3.0.0 it is converted only into a number, or into a boolean when it is exactly `true` or `false`. In 2.x an interpolated number is read as the 2.41.0 reader reads it, and refused where that reader refuses it. One that reader replaces with a default is an invalid value under §4 and §5.

**Booleans refuse in 2.x.** Many 2.41.0 readers test a boolean setting by truthiness, so a string such as `"false"`, `"False"`, `"no"`, `"off"` or `"0"` reads as true. In 2.x, any value in a boolean field that is not a YAML boolean is refused, including an interpolated one. Keeping the old reading could leave a control on that the operator meant to turn off, and silently adopting the new reading could turn a control off. From 3.0.0 an interpolated `true` or `false` converts as described above, and any other non-boolean value is invalid and refused.

### 4. What refuses, by release

| Input | 2.x | 3.0.0 |
| --- | --- | --- |
| Anything any 2.41.0 reader refuses at boot or reload, whatever the strict setting, including `build()` | Refuses | Refuses, except an interpolated value that §3 converts |
| A value in a boolean field that is not a YAML boolean, interpolated or not (§3) | Refuses | Refuses, except an interpolated `true` or `false`, which converts |
| An unknown key or invalid value inside a trust-boundary block (§5), or a REST body key that names such a block and that REST does not apply (§2) | Refuses | Refuses |
| Any other unknown key, in the document or a REST body | Warns with its path and starts or answers; `HANGAR_CONFIG_STRICT=1` refuses | Refuses |
| Any other value the model rejects that the 2.41.0 reader accepts or replaces with a default | Warns with its path and keeps the 2.41.0 value; `HANGAR_CONFIG_STRICT=1` refuses | Refuses |
| `mcp-hangar config check` | Reports every row, exits 1 | Reports every row, exits 1 |

Rules for the table:

- **No refusal is relaxed.** No 2.x release relaxes a refusal that ships in 2.41.0.
- **Row 1 is enumerated from the readers.** It is the set the readers raise, not the set `config check` happens to run.
- **A refused reload keeps the previous configuration,** as it does for the sections reload applies today.
- **3.0.0 has no opt-out.** Refusal is the only behaviour, apart from the approval channels §1 names, `HANGAR_CONFIG_STRICT` is no longer read, and no setting relaxes it.

This record decides what 3.0.0 does with configuration. It does not schedule 3.0.0 or approve its other contents.

### 5. Trust-boundary blocks refuse already in 2.x

`auth: {enabledd: true}` is a gateway that believes it enabled authentication. In 2.41.0 it warns and starts where unauthenticated serving is allowed, for example on loopback or stdio. #1773 already moved the policy blocks to refuse within 2.x, in 2.27.4.

So in 2.x, an unknown key or an invalid value refuses, whatever the strict setting, in every block that grants, restricts or vouches for access:

- `auth`, with its OIDC, OPA and API-key settings;
- `tool_access`;
- the tool and access policy blocks;
- a scope's `tool_projection`, with its pins, enforcement and withdrawals;
- a server's `auth`, `tls` and `tls.peer_identity`;
- `header_exposure`;
- the trust settings of `hot_loading`;
- `ssrf`;
- `headers.param_validation`;
- `ui_resources.tenants`;
- `approvals`, including a plugin channel's block when the plugin registers a sub-model (§1);
- `discovery.security`, and a discovery source's `allowed_namespaces`, `denied_namespaces` and `allowed_mount_paths`. The legacy names under `discovery.security` that the 2.41.0 reader migrates are known keys;
- a server's `capabilities`;
- `interceptors.validators`.

**What this means for upgrades.** Each 2.x minor that moves one of these blocks to the model refuses what it newly rejects there. It ships an `upgrade.d/` note that names the block and the newly refused input. Everything outside these blocks follows §4.

### 6. Secrets are a type, added to the passes that exist

A field that holds a credential has a secret type. A map whose values may hold one has secret-typed values. Such maps include a server's `env` and its upstream `http.headers`.

**Every surface redacts by type.** That covers every surface that serves, exports or records a configuration:

- export;
- backup;
- `GET /config`;
- `GET /config/diff`;
- configuration events;
- logs.

**The name and value-shape passes stay.** Type-based redaction is added to them and never replaces them, so a credential in a field nobody typed as secret is still caught where it is caught today.

**A diff shows that a secret changed, never its value.** The signal that it changed is not an unkeyed hash of the value.

**No served or written surface emits an unredacted dump.** `HangarConfig.to_dict()` returns the builder's own values to its caller, in process. Any surface that serves, exports, backs up or records a configuration, whatever function produces it, applies this section's redaction before anything leaves the process.

**A backup is a redacted record, not a loadable configuration.** Its secrets are redacted, and its `__snapshot__` metadata is outside the model. A configuration is restored from the operator's own document.

### 7. One instance per load, immutable

A load or reload builds a new instance and hands it to every consumer. The instance is never mutated. Replacing the runtime registries with one snapshot that a call reads for its whole life is mcp-hangar/mcp-hangar#1790, and this record does not decide it.

### 8. Acceptance tests

| # | Test | Tier |
| --- | --- | --- |
| T1 | Every file under `examples/` and every whole `config.yaml` block in the docs builds the model. | unit |
| T2 | The same configuration through the file, `config_dict` and reload yields equal models, and so does the part of it the `HangarConfig` builder can express. | unit |
| T3 | An unknown key three levels deep warns with its dotted path, refuses under `HANGAR_CONFIG_STRICT=1`, and makes `config check` exit 1. | unit |
| T4 | Every refusal the 2.41.0 readers raise, enumerated from the readers, still refuses in 2.x, with and without strict mode. | unit |
| T5 | A REST create with an unknown body key is logged in 2.x with the path and the calling principal, and refused under strict mode with the path in the response. A create or update whose body carries `tools` or `access` is refused without strict mode. A body value containing `${...}` is stored literally. | integration |
| T6 | For every secret-typed field, a known value never appears on any surface §6 lists. The test enumerates the fields from the model, so a new secret field is covered without editing it. A credential-shaped value in an untyped field is still redacted. | unit |
| T7 | In 2.x, `"false"`, `"False"`, `"no"`, `"off"`, `"0"` and an interpolated `${X}` with `X=false` are each refused in a boolean field. | unit |
| T8 | A refused reload leaves the previous configuration in force. | integration |
| T9 | `auth: {enabledd: true}` and an invalid value in each §5 block refuse boot, reload and `config check` without `HANGAR_CONFIG_STRICT`, naming the path. | unit |

## Consequences

### Positive

- **One list.** The defect class loses its cause: there is one list of what Hangar reads, and it is the code that reads it.
- **Values are checked before the gateway starts.** `config check` checks values and nested keys, not names against hand-kept lists.
- **REST cannot drop a server key.** The body of a REST server create or update can no longer carry a key that is silently dropped, and it can never interpolate the gateway's environment.
- **Secret fields are redacted by type** on every surface, in addition to today's passes.
- **The model can emit a JSON Schema** for editors and the docs.

### Negative

- **Refactor size.** It touches every reader. mcp-hangar/mcp-hangar#1788 estimates 3-5k changed lines, which must ship as a sequence of PRs of at most 400 non-test lines each.
- **More 2.x warnings.** Every 2.x minor that types a section can add warnings to configurations that were quiet, and each needs an `upgrade.d/` note.
- **Some 2.x refusals.** Some inputs refuse in a 2.x minor, each with an `upgrade.d/` note:
  - a non-boolean value in a boolean field, including an interpolated `${X}`, until 3.0.0;
  - a stale or misspelled key, or an invalid value, in a trust-boundary block (§5), which stops a gateway that started before;
  - a REST server create or update that names a trust-boundary block REST does not apply, which was answered with success before.
- **A misspelled block name only warns in 2.x.** §5 covers what is inside a block. A misspelled name of the block itself, such as `authh` or a discovery source's `denied_namespace`, is an ordinary unknown key until 3.0.0.
- **An untyped plugin block only warns in 2.x.** A misspelled key in the block of a plugin that registers no sub-model reaches the plugin with a warning until 3.0.0.
- **`config check` runs plugin code.** Building the model imports the entry points that register plugin sub-models, so `config check` loads third-party code.
- **3.0.0 breaks stale configurations.** A configuration carrying a stale key starts on 2.x and stops on 3.0.0.
- **`config check` needs the environment.** To check values that come from `${VAR}`, it resolves them like the boot. Run where the variables are unset, it reports them as unresolved.
- **The docs validator changes.** `scripts/check_config.py` in the docs reads `config_schema.py`'s key lists by path. It moves to the model's JSON Schema.
- **Diffs say less about secrets.** Secret-typed maps redact values that are not secret, such as an ordinary `env` entry, so the diff of such a change is less informative.
- **pydantic moves into the configuration core.** It becomes a load-bearing dependency there. A pydantic major upgrade becomes a configuration change.

### Neutral

- **Trust differences stay.** The path-dependent differences in trust (ADR-021, REST permissions, ADR-030) are unchanged and stay outside the model.

## Alternatives Considered

### 1. Keep the key lists and extend them deeper

- **Rejected**: a hand-copied list is the second source of truth the current docstring warns about. It has refused valid keys twice (#1167, #1664). It checks names, not values.

### 2. A JSON Schema file validated with a generic validator

- **Rejected**: the readers would still read a `dict`, so the schema and the readers could disagree. The model can still emit a JSON Schema, which keeps the benefit.

### 3. Dataclasses with hand-written validation

- **Rejected**: pydantic is already a dependency. It gives path-named errors, `extra="forbid"` and secret types without new code to maintain.

### 4. Refuse unknown keys everywhere in the next 2.x minor

- **Rejected**: a stale key that changes nothing would stop a working gateway on upgrade, and `config_schema.py` has promised the change for 3.0.0. §5 takes the narrower case where the unknown key sits at a trust boundary.

### 5. Trust-boundary blocks warn until 3.0.0, like every other block

- **Rejected**: `auth: {enabledd: true}` would keep starting without authentication on loopback and stdio for the rest of 2.x. Hangar fails closed at trust boundaries, as #1773 did for the policy blocks.

## References

- mcp-hangar/mcp-hangar#1764 (epic), #1788 (the model), #1789 (3.0.0 contents), #1790 (runtime snapshot)
- mcp-hangar/mcp-hangar#982, #1167, #1415, #1421, #1664, #1733, #1773, #1834, #2029
- `server/config_schema.py`, `server/config.py` (`prepare_config`, `apply_configuration`), `server/cli/commands/config.py`, `server/api/mcp_servers.py`, `server/api/config.py`, `domain/security/argument_redaction.py`, `domain/model/mcp_server_config.py`, `facade.py`, all in the mcp-hangar 2.41.0 wheel
- [ADR-016](ADR-016-approval-resolution-chokepoint.md), [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md), [ADR-030](ADR-030-an-upstream-is-pinned-by-its-key-at-the-connection.md)
