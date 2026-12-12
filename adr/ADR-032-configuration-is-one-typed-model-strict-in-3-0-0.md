# ADR-032: Configuration Is One Typed Model, and 3.0.0 Refuses What It Cannot Read

**Status:** Proposed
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

**The key schema.** `server/config_schema.py` (426 lines) checks key names at three places:

- the top-level section names;
- the direct child keys of each section;
- the keys of an `mcp_servers.<id>` spec.

Below that, it checks one named removed key. Sections whose children are open-ended maps are opaque. The module's own docstring gives the reason: the deeper keys "live in ~20 modules with no single registry, and a schema hand-copied from twenty readers is a second source of truth that drifts". A drifted schema refuses a valid configuration. That has happened: mcp-hangar/mcp-hangar#1167 and #1664 refused keys the loader reads. A test now reads the loader's source to keep the two lists in step (#1834).

**Strictness.** An unknown key logs `unknown_config_key` and the gateway starts. `HANGAR_CONFIG_STRICT=1` refuses instead. The docstring (L37-42) promises `reject` "from 3.0.0".

**`mcp-hangar config check`** is always strict about key names. Since #1733 it also runs the value checks the boot runs. A value the loader warns about and replaces with a default is, by its own docstring, "not a refusal and is not reported".

**The readers.** `server/config.py` is 2,773 lines with 117 `.get(` calls. Every section reader takes a plain `dict` and decides its own defaults, types and errors. pydantic v2 (`>=2.12.0`) is a declared dependency, imported by one module, `tasks_wire.py`.

**Policy blocks** keep a second key list. `_POLICY_KEYS` in `domain/model/mcp_server_config.py` refuses an unknown key inside a tool or access policy block regardless of strictness (#1773).

### Where the load paths still diverge

The file, reload and `bootstrap(config_dict=...)` paths already share one function, `prepare_config`. It runs `${VAR}` interpolation once over the whole document, then the schema check with its strict mode (#1415, #1421). The `Hangar` builder runs the same key check in `build()`. Two paths still read the configuration their own way:

- **REST create and update** of a server (`server/api/mcp_servers.py`) pick named fields out of the JSON body. Any other body key is neither applied nor refused. `create_mcp_server` documents `volumes`, `network` and `read_only` in its docstring and does not pass them to the command.
- **Every reader below the checked depth.** A misspelled key there is kept and ignored, and a wrong type is caught by whichever reader happens to look.

### Secrets

A document is redacted by key name, with two lists that differ:

- `GET /config` and `GET /config/diff` drop any top-level key containing `secret`, `key`, `token` or `password` (`_SENSITIVE_FRAGMENTS`, `server/api/config.py`);
- `redact_arguments` scrubs nested keys containing those four words, or `auth` or `credential` (`_SENSITIVE_KEY_PARTS`, `domain/security/argument_redaction.py`), plus values that look like credentials.

Until #2029, every `env` value under `mcp_servers` was served verbatim by `GET /config`. A name list can only guess which values are secret. The reader that consumes the value knows.

## Decision

### 1. One typed model of the whole document

The configuration document is one pydantic v2 model:

- **Strict.** Every sub-model sets `extra="forbid"`.
- **Frozen.** The instance cannot be changed after it is built.
- **Whole.** It covers every section, down to the leaves.
- **Built once per load,** by one function.
- **The only input.** Every reader takes the model or one of its sub-models, never the `dict`.

A section whose children are an open-ended map, such as server ids, tenant ids or role assignments, is typed as a map from a free key to a strict model. The keys are free; the values are not.

The model is the single list of keys and types. The key sets in `config_schema.py` and `_POLICY_KEYS` are derived from it or deleted. A key no reader declares therefore cannot be accepted, and a key a reader declares cannot be refused.

### 2. Every path builds the same model

The model is built by:

- the file loader;
- reload;
- `bootstrap(config_dict=...)`;
- the `Hangar` builder;
- `mcp-hangar config check`.

REST create and update validate their body against the same server-spec model, or against a declared subset of it. A body key outside that subset is refused with the path named; it is never dropped.

The model decides shape, not trust. What depends on the path stays with the path:

- [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md): a file endpoint stays outside the SSRF policy, and an API endpoint stays inside it;
- the permission checks of the REST routes, such as `mcp_servers:local_launch` for a server that launches on the gateway host.

### 3. Validation covers values, and every error names its path

The model checks:

- types;
- ranges;
- enumerations;
- cross-field rules, for example that a `mode` has the fields it needs.

Every error names the dotted path from the document root, for example `mcp_servers.m.tools.allow`. Where a reader today warns and substitutes a default, the model reports the same value as invalid (§4 says when that refuses).

### 4. What refuses, by release

| Input | 2.x | 3.0.0 |
| --- | --- | --- |
| Anything that refuses today: an unknown key inside a policy block (#1773), a value the boot refuses (the set `config check` reports since #1733) | Refuses | Refuses |
| An unknown key at any depth | Warns with its path and starts; `HANGAR_CONFIG_STRICT=1` refuses | Refuses |
| A value the model rejects that today's reader accepts or replaces with a default | Warns with its path, keeps today's behaviour and starts; `HANGAR_CONFIG_STRICT=1` refuses | Refuses |
| `mcp-hangar config check` | Reports all three, exits 1 | Reports all three, exits 1 |

Rules for the table:

- **No refusal is relaxed.** No 2.x release relaxes a refusal that ships today. A model that warned where a reader raises would be a fail-open regression.
- **A refused reload keeps the previous configuration,** as today.
- **3.0.0 has no opt-out.** Refusal is the only behaviour, `HANGAR_CONFIG_STRICT` is no longer read, and no setting relaxes it.

This record decides what 3.0.0 does with configuration. It does not schedule 3.0.0 or approve its other contents.

### 5. Settled at acceptance: whether trust-boundary blocks refuse in 2.x

`auth: {enabledd: true}` is a gateway that believes it enabled authentication. In 2.41.0 it warns and starts. #1773 already moved the policy blocks to refuse in a minor release, as a security fix. The register will record one of these at acceptance:

- **(a) As written in §4.** Only today's refusals refuse in 2.x.
- **(b) Widen the refusal now.** In 2.x, an unknown key or invalid value refuses in every block that grants or restricts access, as the policy blocks already do. That covers `auth`, `tool_access`, approvals, the L7 and egress blocks, and `tls.peer_identity`. Everything else follows §4.

### 6. Secrets are a type, interpolated in the model

`${VAR}` and `${VAR:-default}` are resolved while the model is built, before its values are validated. An interpolated `port: ${PORT}` is therefore checked as an integer.

A field that holds a credential has a secret type. A map whose values may hold one, such as a server's `env` or upstream `headers`, has secret-typed values. The redacted surfaces are:

- export;
- `GET /config`;
- `GET /config/diff`;
- configuration events;
- logs.

Each one serialises a secret-typed value as redacted, by type, whatever the key is called. `_SENSITIVE_FRAGMENTS` stops applying to configuration documents. A diff reports that a secret changed, never its old or new value.

### 7. One instance per load, immutable

A load or reload builds a new instance and hands it to every consumer. The instance is never mutated. Replacing the runtime registries with one snapshot that a call reads for its whole life is mcp-hangar/mcp-hangar#1790, and this record does not decide it.

### 8. Acceptance tests

| # | Test | Tier |
| --- | --- | --- |
| T1 | Every file under `examples/` and every whole `config.yaml` block in the docs builds the model. | unit |
| T2 | The same document through the file, `config_dict`, the `Hangar` builder and reload yields equal models. | unit |
| T3 | An unknown key three levels deep warns with its dotted path, refuses under `HANGAR_CONFIG_STRICT=1`, and makes `config check` exit 1. | unit |
| T4 | Each refusal that 2.41.0 ships still refuses, with and without strict mode. | unit |
| T5 | A REST create with an unknown body key answers 4xx with the path, and stores nothing. | integration |
| T6 | For every secret-typed field, a known value never appears in export, `GET /config`, `GET /config/diff`, events or logs. The test enumerates the fields from the model, so a new secret field is covered without editing it. | unit |
| T7 | A refused reload leaves the previous configuration in force. | integration |

## Consequences

### Positive

- **One list.** The defect class loses its cause: there is one list of what Hangar reads, and it is the code that reads it.
- **Values are checked before the gateway starts.** `config check` checks values and nested keys, not names two levels deep.
- **REST cannot drop a key.** A REST body can no longer carry a key that is silently dropped.
- **Redaction follows the value's type,** not its name, on every surface.
- **The model can emit a JSON Schema** for editors and the docs.

### Negative

- **Refactor size.** It touches every reader. mcp-hangar/mcp-hangar#1788 estimates 3-5k changed lines, which must ship as a sequence of PRs of at most 400 non-test lines each.
- **More 2.x warnings.** Every 2.x minor that types a section can add warnings to configurations that were quiet, and each needs an `upgrade.d/` note.
- **3.0.0 breaks stale configurations.** A configuration carrying a stale key starts on 2.x and stops on 3.0.0.
- **Diffs say less about secrets.** Secret-typed maps redact values that are not secret, such as an ordinary `env` entry, so the diff of such a change is less informative.
- **pydantic moves into the configuration core.** It becomes a load-bearing dependency there. A pydantic major upgrade becomes a configuration change.

### Neutral

- **Builder and internal APIs.** `HangarConfig.to_dict()` and functions that today return the configuration `dict` keep returning one through 2.x, dumped from the model.
- **Trust differences stay.** The path-dependent differences in trust (ADR-021, REST permissions) are unchanged and stay outside the model.

## Alternatives Considered

### 1. Keep the key lists and extend them deeper

- **Rejected**: a hand-copied list is the second source of truth the current docstring warns about. It has refused valid keys twice (#1167, #1664). It checks names, not values.

### 2. A JSON Schema file validated with a generic validator

- **Rejected**: the readers would still read a `dict`, so the schema and the readers could disagree. The model can still emit a JSON Schema, which keeps the benefit.

### 3. Dataclasses with hand-written validation

- **Rejected**: pydantic is already a dependency. It gives path-named errors, `extra="forbid"` and secret types without new code to maintain.

### 4. Refuse unknown keys everywhere in the next 2.x minor

- **Rejected**: a stale key that changes nothing would stop a working gateway on upgrade, and `config_schema.py` has promised the change for 3.0.0. §5 covers the narrower case where the unknown key sits at a trust boundary.

## References

- mcp-hangar/mcp-hangar#1764 (epic), #1788 (the model), #1789 (3.0.0 contents), #1790 (runtime snapshot)
- mcp-hangar/mcp-hangar#982, #1415, #1421, #1733, #1773, #1834, #2029
- `server/config_schema.py`, `server/config.py` (`prepare_config`, `apply_configuration`), `server/api/mcp_servers.py`, `server/api/config.py`, `domain/security/argument_redaction.py`, `domain/model/mcp_server_config.py`, all in the mcp-hangar 2.41.0 wheel
- [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md)
