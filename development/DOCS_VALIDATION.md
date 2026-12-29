# Documentation Validation

These docs are published independently of the [`mcp-hangar`][src] product, so
they can drift: a symbol gets renamed or removed in the code, but the docs keep
referencing the old name. This page describes the control that catches that
drift and the review steps that automation cannot cover.

[src]: https://github.com/mcp-hangar/mcp-hangar

## Automated checks

Seven scripts run in CI (`.github/workflows/validate-docs.yml`) on every pull
request, on push to `main`, and weekly: links, CLI commands, Kubernetes
manifests, PromQL, version currency, config blocks and symbol drift, with the
freshness and config gates' `--selftest` run ahead of the check each guards.
They are separate because they need different things: the link checker needs
only this repository; the others need the product source, the operator
repository or `promtool` beside it.

### Links and anchors

`scripts/check_links.py` resolves every relative link, and for a Markdown target
also the `#anchor`, against the headings that file actually produces. Run it
locally with no arguments and no product checkout:

```bash
python scripts/check_links.py
```

Two things it does that are easy to get wrong, both found by running it against
this repository rather than by reasoning:

- an underscore survives slugging, so a heading written as `startup_checks` in
  backticks becomes `#startup_checks`. Stripping the underscore as emphasis
  markup reported eight live anchors as broken.
- an explicit `{#custom-id}` on a heading wins over the slug. `reference/tools.md`
  uses 22 of them; without honouring those, every link into that page failed.

External URLs are not checked -- liveness is flaky, rate-limited and needs the
network. Bare `#fragment` self-links are not checked either: the renderer emits
ids for things that are not headings, so the heading set is not the full anchor
set for a link into the same page.

If the extraction ever matches nothing, the script **fails** rather than
reporting success over an empty set. A gate that cannot fail is not a gate.

### CLI commands

`scripts/check_cli.py` checks that every `mcp-hangar <command>` a bash block
tells the reader to run is a command the CLI actually registers, including the
second level for groups (`auth`, `completion`).

```bash
python scripts/check_cli.py --source /path/to/mcp-hangar
```

**Extraction is from ```bash fences only, and that is the whole difficulty.** A
naive `mcp-hangar\s+(\w+)` over the full text reports sixteen phantom
subcommands -- `mcp-hangar resource`, `mcp-hangar spec`, `mcp-hangar kubectl` --
every one of them prose or a YAML fragment that happens to follow the product
name. A gate that noisy gets switched off, so the match must sit where a command
sits: at the start of a line, or after a pipe, `&&`, `;`, `sudo`, or a prompt.

The command set is parsed out of the CLI source rather than imported, because
this job checks the product out but does not install it. That tradeoff has one
failure mode -- a change in how commands are registered would stop finding them
-- so the script **fails when it finds implausibly few** rather than approving
everything by default.

**It also checks that the blocks under `getting-started/` can be pasted.** An
interactive zsh, the macOS default, does not treat `#` as a comment, so a comment
in a shell block there fails the check, and so does a leading `$` prompt. Put the
explanation in the text around the block and the output in a `text` block.

### Kubernetes manifests

`scripts/check_manifests.py` validates every `mcp-hangar.io` manifest in a
```yaml fence against the operator's CRDs -- the kind, the `apiVersion`, every
`spec` key, and every key one level into `spec.capabilities`.

```bash
python scripts/check_manifests.py --operator /path/to/mcp-hangar-operator
```

The schema is read from the operator repository's `config/crd/bases`, never
from a copy kept here. A copied schema drifts, and a drifted schema is a gate
that approves the wrong thing.

**It also gates the website**, which had no check of this class at all. The site
keeps its manifests in `.astro` template literals rather than fenced blocks, so
`--ext` selects the extractor:

```bash
python scripts/check_manifests.py --ext astro,mdx,ts \
    --docs /path/to/mcp-hangar-website/packages/site/src \
    --operator /path/to/mcp-hangar-operator
```

That corpus was unchecked until 2026-09-09, and both homepage `MCPEgressPolicy`
snippets had drifted into manifests `kubectl apply` rejects — `spec.tools` with
prefixed globs, no `targetRef` — while every manifest in *these* docs stayed
correct. One corpus was gated and the other was not, and the ungated one is the
page most people see. The website's CI runs this against its own tree.

**Served is not the same as current.** `v1alpha1` is still served for
conversion, so a manifest using it is valid to the API server and is still the
wrong thing to teach -- that is the defect the product's own
`examples/kubernetes/` carried until mcp-hangar/mcp-hangar#928. The gate
therefore requires the *storage* version, not merely a served one.

Kubernetes' own kinds sharing a fence -- `Secret`, `ConfigMap`, `Deployment` --
are not checked. Those are the API server's schema, and `kubeconform` is the
tool for that if it is ever wanted.

### PromQL

`scripts/check_promql.py` wraps every query in a ```promql fence as a recording
rule and hands the set to `promtool check rules` -- there is no "parse this
expression" mode, so this is the way to reach the parser.

```bash
python scripts/check_promql.py --promtool /path/to/promtool
```

Two things it has to get right, both learned from the repository rather than
reasoned out:

- **queries are written two ways here.** The guides separate them with blank
  lines and a `#` comment above each; the runbooks put one whole query per line
  with nothing between. Splitting on blank lines alone merged the runbooks'
  queries and reported nine valid ones as broken. A line beginning with an infix
  operator, or following one with unbalanced brackets, continues the query
  above it.
- **`promtool check rules` answers `SUCCESS: 0 rules found` for an empty file.**
  If the extraction ever yields nothing, promtool reports success and the gate
  has checked nothing. The script fails on an implausibly small count, and
  cross-checks the number promtool reports against the number of rules written.

### Version currency

`scripts/check_freshness.py` turns a stale "current version" claim into a build
error instead of something a reader finds.

```bash
python scripts/check_freshness.py --source /path/to/mcp-hangar
```

A line that says something is **current**, **latest**, or true **today** and
names a version is a promise with a shelf life -- the page keeps reading
plausibly long after it stops being true. `architecture/OVERVIEW.md` advertised
core `v1.6.0` and operator `v0.14.0` three releases after both had moved, and
`getting-started/installation.md` told readers `pip install` resolves to
`2.7.0` when it resolved to `2.9.0`.

A statement about the past is not a currency claim and is never flagged:
"since 2.6.0", "fixed as of 2.5.0", "shipped in 2.0.0" stay true forever. A gate
that cannot tell those apart is one somebody switches off.

**The first fix to reach for is not naming the version.** Point at the generated
*Released artifacts* table, or at what `pip install` prints. All five claims
that existed when this gate landed were fixed that way, and none of them needed
a token.

Where a page genuinely must name the current version, it carries one:

```markdown
<!-- verified-against: 2.11.0 -->
```

That permits currency claims in the file, and fails the build once the released
version is more than one minor ahead of it. The token is an acknowledgement that
a human re-read the page, so it is deliberately **not** bumped automatically -- a
bot that advances it turns the gate into a formality.

**Upgrade coverage.** The same script asserts that `upgrade.md` has an `## Upgrade
to X.Y` section for the released minor. This is a different failure from the two
above, and the reason it is worth its own assertion: both of those check what a
page *says*, and neither notices a page that says nothing. `upgrade.md` stopped
at 2.7.0 while 2.9.0 was released -- two releases that removed public API, each
with a changelog entry reading "see `UPGRADE.md`", and nothing there to see. All
five other gates were green over it.

A release with no migration steps satisfies the gate with a one-line section
saying so. That is the intended cost: cheap to write, and it distinguishes
"nothing to do" from "nobody wrote it yet", which a reader cannot do from an
absence.

### Config blocks

`scripts/check_config.py` pushes every `config.yaml` block in the docs through
the product's own config schema.

```bash
python scripts/check_config.py --source /path/to/mcp-hangar
```

This gate was blocked for months, and the reason is the useful part. The obvious
implementation -- run each block through `load_configuration()` -- **validates
nothing**: `config.yaml` had no schema, so the loader accepted `commandd:
[python]`, `idle_tt1_s: 60` and a whole misspelled `authh:` section without a
word. A gate built on it would have been green over a documented typo.

So the schema was built first, in the product
(mcp-hangar/mcp-hangar#984), and this consumes it. It is deliberately **not** a
key allowlist kept here: that would be a copy of `server/config.py` living one
repository away from the code it describes, and a drifted copy either misses new
keys or rejects them. Both are worse than nothing.

`config_schema.py` imports only `os` and `typing`, so it is loaded from the
source checkout by path -- installing the product to lint prose is a hammer this
job does not need.

**Both directions, because one of them proves nothing about the other.** The
check above proves documented keys exist. It cannot prove existing keys are
documented, and that asymmetry hid a whole section: `resource_links` was read by
the product, had `mcp_hangar_resource_links_evicted` for tuning it, and appeared
nowhere in this repository — silently, because nothing looks for an absence. So
every section in `SECTIONS` is also checked against `reference/configuration.md`.

The reverse check is deliberately loose — it asks whether the section name
appears in the reference at all, not whether it has a heading of its own. A
strict form would need an exception list, and an exception list is where the
next undocumented section would go to hide.

What it catches is a reader copying a block and getting a setting that silently
does not apply. Note that `rate_limit` exists **both** at the top level (`rps`,
`burst`, `per_caller`) and under `auth`, and they take different keys; the nesting is the easy
thing to get wrong.

Depth matches the schema: section names, each section's own keys, and
`mcp_servers.<id>` spec keys. Deeper keys are not checked, because below that
level there is no single reader in the product to enumerate from.

**A note that tells an operator to delete a key has to show the key.**
`upgrade.md` is synced from the product's `UPGRADE.md` by
`scripts/sync_upgrade_guide.py`, and a release that removes a key says so with
the key in a fence -- 2.20.0 removed `tool_access.rules` and a group's
`circuit_breaker.reset_timeout_s`, and showed both. Read as configuration, those
blocks fail this gate on the very keys they tell the reader to delete, which is
what turned the sync PR, and every docs PR behind it, red until the fences were
changed by hand (#339).

So a fence that illustrates a key being removed carries a marker on the line
above it:

```markdown
<!-- config-check: skip -->
```

One blank line may sit between the marker and the fence, because `MD031` wants a
fence surrounded by blank lines. The marker covers **the one fence beneath it**
and nothing else, so it cannot be put at the top of a page to quiet the rest;
and a marked block is not counted towards the minimum block count, so marking
enough of the corpus fails this gate rather than silencing it.

The marker belongs in the note itself, in the product's `upgrade.d/` fragment,
because the sync copies the note verbatim and adds nothing. An **unmarked**
`yaml` fence that uses a removed key is still rejected, and `--selftest` pins
both directions -- it runs in CI ahead of the check it guards:

```bash
python scripts/check_config.py --selftest
```

### Config blocks on the published wheel

`scripts/check_config_published.py` asks the released product, not the source
tree, whether each documented configuration would start. Its own workflow
(`.github/workflows/config-published.yml`) installs `mcp-hangar` from PyPI into
a virtualenv every night and on a PR that touches a page, and the script runs
that install's `mcp-hangar config check` on every `yaml` fence whose top level
has `mcp_servers`:

```bash
python -m venv /tmp/hangar && /tmp/hangar/bin/pip install mcp-hangar
python scripts/check_config_published.py --venv /tmp/hangar
```

The key check above cannot see a value the gateway refuses. 2.37.0 made
`tool_projection.flat` required on a front door, and nine examples with valid
keys, two of them in the quickstart, described a gateway that refused to start
(mcp-hangar/mcp-hangar#1374). Run over the docs as they were before the fix,
this gate names exactly those nine.

*Since 2.44.0* `config check` resolves `${VAR}` as the boot does and refuses a
variable that is not set, so the script sets a placeholder for each `${VAR}` a
block names without a default.

A fragment, one section or one server entry, is not a whole configuration and
is not checked. `adr/` is left out: a decision record shows elided values, and
an Accepted ADR cannot be edited. A fence marked `config-check: skip` is
skipped here too. A fence shown because the gateway refuses it carries the
reason on the line above it, and the gate checks both the refusal and the text:

```markdown
<!-- config-check: refused That surface must be chosen explicitly -->
```

As with `skip`, a whole "before" configuration in an upgrade note needs this
marker written in the note itself, in the product's `upgrade.d/` fragment:
`upgrade.md` is copied verbatim, and an unmarked refused block turns the sync
PR red.

It also runs the configuration reference's steps for filling `flat` against a
stub upstream: `flat: []` is accepted and `pin` prints the tool, `pin --write`
writes `pins` and leaves `flat` alone, and without `flat` both `config check`
and `pin` refuse the file. It runs the quickstart's `init` and `add git` steps
and `init --skip-test` the same way, in a fresh home each, and compares the
entry `add git` writes with the one the quickstart shows. A `text` fence that
quotes the front-door refusal must be what `config check` prints, up to the
page's `...`. The job is not required. A core release that refuses
a documented example turns it red on the next nightly run and on every PR that
touches a page, until the page is fixed.

### Symbol drift

`scripts/validate_docs.py` extracts high-signal identifiers from every Markdown
file and verifies each one still exists in the product source tree. It runs in
CI (`.github/workflows/validate-docs.yml`) on every pull request, on push to
`main`, and weekly, and fails the build on any "phantom" reference.

It checks three identifier classes, chosen because they grep cleanly with a low
false-positive rate:

| Class | Pattern | Notes |
| --- | --- | --- |
| MCP tools | `hangar_*` | Must appear as a registered tool name in source. |
| Prometheus metrics | `mcp_hangar_*` | The Counter `_total`/`_seconds`/etc. suffix is appended at exposition, so the base name is matched. |
| Environment variables | `MCP_*`, `HANGAR_*` | `${VAR}` config-interpolation placeholders are ignored (those are user-chosen, not Hangar's own vars). |

The `changelog.md` is excluded (it is an immutable historical record that names
removed symbols on purpose). Deliberate exceptions -- old tool names in
migration tables, example-only env vars -- live in the `ALLOWLIST` near the top
of the script, each with a justifying comment.

### Running it locally

```bash
# Default source path is ../mcp-hangar
python scripts/validate_docs.py

# Or point at an explicit checkout
python scripts/validate_docs.py --source /path/to/mcp-hangar
# or: MCP_HANGAR_SRC=/path/to/mcp-hangar python scripts/validate_docs.py
```

Exit `0` = clean, `1` = phantom reference(s) found. When a finding is a genuine
rename, fix the doc; when it is an intentional historical/example reference, add
it to `ALLOWLIST`.

## What automation does NOT cover

The validator catches renamed/removed *symbols*. It cannot judge structure or
prose. Review these by hand when the product changes, or when touching the
relevant docs:

- **REST / WebSocket routes** -- path + method + `/api` prefix. Verify against
  `src/mcp_hangar/server/api/` route definitions and the `/api` mount in
  `server/lifecycle.py`.
- **Nested config keys** -- YAML structure under `mcp_servers`, `auth`,
  `discovery`, etc. Verify against the config parsers in
  `src/mcp_hangar/server/config.py` and the relevant value objects.
- **Class / event / enum names** in architecture docs and ADRs.
- **Version accuracy** -- cookbook / guide version claims should match the
  release a feature actually shipped in, per the product's `CHANGELOG.md`. This
  repository's own `changelog.md` is written by release-please from the docs PR
  titles; do not edit it by hand.

## When the product changes

1. Run the validator locally against your `mcp-hangar` checkout.
2. Fix any phantom symbol references it reports.
3. Manually review the structural items above for the area you changed.
4. If a feature shipped in a new release, check that any cookbook/guide that
   references a version names the release the feature actually shipped in.
