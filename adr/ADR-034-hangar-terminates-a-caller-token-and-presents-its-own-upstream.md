# ADR-034: Hangar Terminates the Caller's Token and Presents Its Own Credential Upstream

**Status:** Accepted
**Date:** 2026-12-12
**Authors:** MCP Hangar Team

## Context

The MCP roadmap of 2026-08-22 makes agent identity a priority area. Epic mcp-hangar/mcp-hangar#1896 lists what that area changes for an intermediary. These mechanisms are in scope:

- **DPoP.** SEP-1932, "DPoP Profile for MCP", is an open proposal. DPoP (RFC 9449) binds a token to a key the client proves on every request.
- **Workload identity federation.** SEP-1933, also an open proposal, uses an RFC 7523 JWT bearer grant and OIDC discovery for workloads "such as those deployed in Kubernetes or cloud environments".
- **ID-JAG.** The identity-assertion grant behind Enterprise-Managed Authorization.
- **Token exchange.** RFC 8693 token exchange, with its `act` (actor) claim.
- **Sub-agents** that hold narrower authority than their parent.

The Enterprise interest group lists "authorization handoff across proxies, and policy enforcement at the gateway" as an open gap.

### What core 2.41.0 does

This section describes the published 2.41.0 wheel.

**Inbound.** HTTP callers present an API key or a JWT. `auth/infrastructure/jwt_authenticator.py` validates signature, expiry, issuer and audience. It supports several issuers (`oidc.issuers`) and an opt-in per-tenant audience binding (RFC 8707, `strict_tenant_audience`). Only the `Bearer` scheme is recognised, and a JWT principal is always of type `USER`.

**Outbound.** Hangar authenticates to an upstream with nothing, or with a credential from configuration: API key, bearer token or basic (`AuthType`, `http_client.py`). The caller's own token is never forwarded: no caller header is copied upstream, and outbound authentication comes only from configuration (`http_client.py`).

**One client per upstream.** Each remote upstream has one HTTP client, and one MCP session where the upstream still uses sessions, opened by Hangar itself with no caller present. Discovery, the pin re-check and health checks use it, and so does every caller's call.

**Absent.** None of DPoP, RFC 8693, ID-JAG, the JWT bearer grant or SPIFFE is implemented.

**The Kubernetes operator** calls core's API with a static API key from a Secret. mcp-hangar/mcp-hangar-operator#223 proposes a projected ServiceAccount token instead. On 2026-10-12 the maintainers postponed it: trusting the cluster's OIDC issuer differs per distribution and touches core authentication.

### Why this cannot stay a configuration detail

A DPoP-bound token cannot be forwarded: Hangar would need the client's private key to produce the proof the upstream checks. An intermediary therefore has three choices:

- terminate the caller's token and present a credential of its own;
- refuse sender-constrained callers;
- pretend the token is a bearer token.

Hangar presents either nothing or a static credential of its own. The upstream sees Hangar, never the caller, and every caller reaches the upstream with the same authority.

## Decision

### 1. Hangar is a termination point, never a pass-through

The caller's credential ends at Hangar. Hangar validates it, decides policy on the principal it yields, and presents its own credential upstream. It never forwards the caller's token.

### 2. Inbound: a sender-constrained token is accepted only with its proof

**Where.** These rules hold wherever Hangar authenticates a caller over HTTP: `/mcp` in every tool-access mode, the REST API and `/api/ws/events`. The `DPoP` authorization scheme is recognised wherever `Bearer` is, including the exemptions that key on a bearer credential, and the challenge Hangar sends names it.

**A bound token needs its proof.** A token that carries a confirmation claim (`cnf`) is never treated as a bearer token:

- **`cnf.jkt` (DPoP).** Accepted only with a valid DPoP proof in the same request.
- **`cnf.x5t#S256` (mTLS, RFC 8705).** Refused. Hangar terminates no TLS, so it cannot see the client certificate. Accepting such tokens through a certificate forwarded by a trusted proxy needs its own decision.
- **Any other confirmation method** is refused.

**What a DPoP proof must satisfy** (RFC 9449 §4.3):

- `typ` is `dpop+jwt`, `alg` is an asymmetric algorithm Hangar allows, and the signature verifies with the embedded public key;
- the thumbprint of that key equals the token's `cnf.jkt`;
- `htm` equals the request method;
- `htu` equals the scheme and authority of the configured `oidc.resource_uri` plus the request path, never a value derived from the `Host` header. DPoP requires `resource_uri` to be set;
- `ath` equals the hash of the access token;
- `iat` is within the accepted window;
- `nonce`, when Hangar issues nonces, is one any replica accepts. An unknown or expired nonce is refused with a fresh one, never skipped.

**Each proof is used once.** A proof's `jti` is single-use within the accepted window. Hangar records it with a synchronous unique insert into the shared PostgreSQL store of [ADR-020](ADR-020-high-availability.md) (More Than One Gateway: What Is Shared, What Is Leased, and What Stays Local) before the request is served. A duplicate is refused.

**DPoP needs coordination.** Inbound DPoP is enabled only when a `coordination:` block is configured. Without one, a DPoP-bound token is refused, since uncoordinated replicas behind one Service would each hold their own record. A replica that cannot reach the store refuses DPoP requests rather than accept a possible replay.

### 3. Outbound: one credential mode per upstream

Each remote upstream declares how Hangar authenticates to it, with one of four modes:

| Mode | Upstream sees | Source |
| --- | --- | --- |
| `static` | Hangar, with a configured secret | The `auth` block of 2.41.0, unchanged |
| `token_exchange` | The caller, with Hangar as actor when the authorization server records it (§3) | RFC 8693 at an authorization server: `subject_token` is the caller's validated inbound token, Hangar authenticates as itself, and `audience` and `resource` name the upstream |
| `workload_identity` | Hangar itself | A short-lived token for Hangar's workload identity, through an RFC 7523 JWT bearer grant (SEP-1933) |
| `id_jag` | The caller, through the enterprise IdP | Hangar exchanges the caller's validated inbound token, at the IdP that issued it, for an identity-assertion grant, and redeems that grant at the upstream's authorization server through RFC 7523 |

`token_exchange` and `id_jag` are caller modes: the credential depends on the caller. `static` and `workload_identity` are service modes.

**Hangar's identity at the authorization server.** In a caller mode Hangar authenticates to the authorization server as a client, with credentials from configuration. In step 1 of §5, a `token_exchange` request carries no `actor_token`. From step 2, once `workload_identity` exists, Hangar may also present its workload token as the `actor_token` of that request.

**Fail closed.** A mode that cannot obtain a token refuses the call. It never falls back to another mode.

**Traffic Hangar starts itself.** Connecting, `initialize`, discovery, listing, the pin re-check and health checks have no caller. An upstream in a caller mode therefore also declares a service credential (`static` or `workload_identity`). That credential is used only for this traffic, never for a caller's call. An upstream in a caller mode without one is refused at configuration load.

**Calls with nothing to exchange are refused.** Under a caller mode, a call is refused when the caller has no token Hangar can exchange:

- a stdio principal;
- a caller authenticated with an API key;
- a call resumed after approval ([ADR-016](ADR-016-approval-resolution-chokepoint.md), approval resolution) or deferral once the inbound token has expired. The caller retries with a fresh token.

**One connection per caller.** Under a caller mode, each cache key below has its own upstream connection, and its own MCP session where the upstream uses sessions. These connections are bounded in number: at the bound the least recently used one is closed, and its caller reconnects on the next call. A connection is also closed when its cached token is evicted. The shared connection of 2.41.0 carries only the traffic Hangar starts itself.

**One catalogue.** The tools Hangar lists, projects and pins are the ones the service credential sees:

- a tool the upstream hides from a caller fails at the upstream when called;
- a tool the upstream shows to some callers but not to the service credential is not served.

**Narrow tokens.** An exchanged token is requested for one upstream and the narrowest scope that policy allows.

**Scoped caching.** An exchanged token is cached under a key of the inbound token's hash, the requested scope and the upstream, so a token obtained with one inbound token is never used for another. It is kept until the earlier of its own expiry and the inbound token's.

**Where the subject token may go.** The caller's token is sent only to the token endpoint of its own issuer, taken from the discovery document of an issuer the configuration lists, or to an authorization server that operator-written configuration declares trusted for that issuer. Under a caller mode, the mode, the authorization server and the upstream's endpoint are set only in operator-written configuration. They are never set through REST create or update, hot loading, discovery, or a restore from the durable store.

This extends to the authorization server the trust that [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md) (A Remote Upstream in the Configuration File Stays Outside the SSRF Policy) gives a remote upstream named in the configuration file.

**What the authorization server must do.** Under `token_exchange`, the authorization server decides the issued token's subject, which may legitimately differ from the inbound `sub`, for example as a pairwise identifier. It must name Hangar as the newest actor and keep the inbound chain under it. Hangar relies on it for both and does not inspect the issued token. RFC 8693 does not require a server to add an actor when the request carries no `actor_token`, so the server must be configured to derive the actor from Hangar's client authentication. Hangar cannot detect a server that does not.

The ID-JAG draft has an optional `act` claim but does not define when it is issued. Under `id_jag`, Hangar does not rely on being named as one.

### 4. Delegation is a property of the principal

When an inbound token carries an `act` claim (RFC 8693 §4.1), the principal Hangar builds keeps the delegation chain.

**What policy reads.** As RFC 8693 §4.1 requires, access control uses only the token's top-level claims and the actor that the top-level `act` names: `sub` and the top-level actor. Nested prior actors are informational: they are recorded in events, and no rule may key on them.

**Where actor rules live.** Rules keyed on the top-level actor live in the tool-access policy, which [ADR-028](ADR-028-the-front-door-invoke-gate-is-the-tool-access-policy.md) (One Invoke Authorization Contract for HTTP and Stdio) §3 makes a policy that only narrows an authorized call. A sub-agent can therefore be given narrower authority than the agent that delegated to it. The tool-access policy of 2.41.0 has no actor key, so this key is new.

**Nothing keyed on an actor widens what `sub` alone holds.**

- The actor chain is not part of the input OPA receives, so no OPA rule can allow on it.
- An OPA allow that overrides an RBAC denial cannot lift a tool-access refusal keyed on the actor.

**What is recorded and carried.**

- Events record the whole chain.
- When Hangar exchanges such a token, the subject token carries the chain, and the authorization server adds Hangar as the newest actor, under `token_exchange` and as §3 qualifies it.

### 5. All four modes are decided now, and are built in a fixed order

SEP-1932 and SEP-1933 are open proposals, and ID-JAG is an extension. This record fixes the shape of all four outbound modes and of inbound DPoP now, so each one is built to the same contract. They are built in this order:

1. **Inbound DPoP (§2), the delegation chain in the principal (§4) and outbound `token_exchange`.** Together they answer the handoff gap the Enterprise interest group names: a sender-constrained caller, and the caller's identity reaching the upstream.
2. **Outbound `workload_identity`.** Hangar's static upstream secrets can be replaced.
3. **Outbound `id_jag`.**

**When a proposal changes.** If SEP-1932 or SEP-1933 changes before its step is built, the implementation follows the accepted text. A change to anything §2 to §4 require is a new decision, not a silent drift.

### 6. The operator authenticates to core as a workload

The Kubernetes operator authenticates to core with a projected, audience-bound ServiceAccount token instead of the static API key (operator#223). This answers the postponement of 2026-10-12 by naming what core needs first. In 2.41.0 only the audience check exists, and only when `oidc.resource_uri` is set:

- **Issuer and subject binding.** A permission can be bound to one issuer and one exact subject. The operator's permissions are bound to the cluster issuer and the operator's ServiceAccount subject. Another ServiceAccount, or another issuer asserting the same subject, gets none of them.
- **Per-issuer trust.** An issuer entry can name the CA that serves its discovery and JWKS documents, since a cluster issuer is usually served under the cluster's own CA.
- **Audience.** The token's audience is core's configured resource URI.
- **Principal type.** The principal is recorded as a service account, not a user.

**Change-over.** For one release both credentials are configured and the operator presents the ServiceAccount token. The API key is not a retry path. In the next release core removes the operator's API key.

### 7. Acceptance tests

| # | Test | Tier |
| --- | --- | --- |
| T1 | A token with `cnf.jkt` and no DPoP proof is refused on `/mcp`, REST and `/api/ws/events`. With a valid proof it is accepted. | live (streamable HTTP) |
| T2 | A DPoP proof replayed against a second replica is refused, and a nonce issued by one replica is accepted by another. | live, two replicas |
| T3 | A proof for another method, URL or token, a proof signed by a key other than `cnf.jkt`, and a proof outside the `iat` window are each refused. | unit |
| T4 | A token with `cnf.x5t#S256` is refused, and a DPoP-bound token is refused when no `coordination:` block is configured. | integration |
| T5 | Under `token_exchange`, the upstream receives the token the authorization server issued for the caller, never the caller's token. When the exchange fails, the call is refused and no other credential is sent. | live |
| T6 | Under a caller mode, discovery uses the service credential, a stdio or API-key caller is refused, and two callers never share an MCP session or an exchanged token. | live |
| T7 | A parent and its sub-agent with the same `sub` and different `act` get different cached tokens, two inbound tokens with the same `sub` and different scope or client never share one, and no cached token outlives the inbound token. | unit |
| T8 | A tool-access rule on the top-level actor refuses a sub-agent its parent may call as, and an OPA allow does not lift it. A rule keyed on a nested actor is refused at configuration load, and the OPA input carries no actor. | live |
| T9 | A proof whose `htu` matches the `Host` header but not `resource_uri` is refused, and a replica that cannot reach the store refuses DPoP requests. | integration |
| T10 | A caller-mode upstream without a service credential is refused at configuration load. REST create, `PUT` or `PATCH /api/mcp_servers/{id}`, hot loading, discovery and restore cannot set a credential mode, an authorization server or the endpoint of a caller-mode upstream. | integration |
| T11 | The subject token is sent to no authorization server other than its issuer's or one the configuration declares trusted for that issuer. | integration |
| T12 | The operator's L7 push is attributed to its ServiceAccount subject with no `HANGAR_API_KEY` set. Another ServiceAccount, or another issuer asserting the same subject, gets no operator permission. | operator e2e |

Per-request controls are verified over real streamable HTTP, not with a mock context.

## Consequences

### Positive

- **The answer is stated.** Hangar's answer to "authorization handoff across proxies" is written down: termination, then exchange or workload identity, never pass-through.
- **Upstreams can see who the caller is,** and narrower authority for sub-agents is expressed in policy that only narrows.
- **The operator's static admin key goes away.**

### Negative

- **Authorization-server dependency.** A caller mode needs an authorization server that supports RFC 8693 or ID-JAG, and adds a round trip to the first call per cache key.
- **A database round trip per DPoP request.** The replay record adds a synchronous insert on the call path of every DPoP request, and DPoP stops when the store is unreachable.
- **DPoP needs PostgreSQL.** A deployment without a `coordination:` block, even a single replica, refuses DPoP-bound tokens.
- **Connections per caller.** A caller mode opens one upstream connection per cache key instead of one per upstream.
- **Callers without a token lose access** to caller-mode upstreams: stdio callers, API-key callers, and resumptions after the token expired.
- **No caller mode for Kubernetes-managed upstreams.** The operator registers upstreams through REST, so an upstream defined in an MCPServer resource can use only a service mode. Opening REST to caller modes would need its own permission, as `tls.peer_identity` has under [ADR-030](ADR-030-an-upstream-is-pinned-by-its-key-at-the-connection.md), and its own decision.
- **One catalogue.** An upstream that shows different tools to different callers is served only the tools its service credential sees.
- **mTLS-bound tokens are refused** until a decision covers certificates forwarded by a proxy.
- **Moving targets.** SEP-1932 and SEP-1933 are open, and an adopted profile may have to change with them.
- **Hangar can be missing from the chain.** An authorization server that does not record Hangar as actor issues a token that names only the caller, and Hangar cannot detect it. Under `id_jag` the draft leaves open whether an actor is recorded.
- **An early commitment to ID-JAG.** ID-JAG expects an identity assertion as the subject, and its audience must be the requesting client's `client_id`. `id_jag` works only where the token callers present to Hangar is such an assertion. Where `oidc.resource_uri` is set, the assertion's audience must also include it.
- **More exchanges.** A refreshed inbound token is a new cache key, so it costs a new exchange and a new upstream connection.
- **More configuration.** Per-upstream credential modes add configuration that the one typed configuration model of [ADR-032](ADR-032-configuration-is-one-typed-model-strict-in-3-0-0.md) must cover.

### Neutral

- **`static` stays.** It remains the default and is unchanged.
- **Out of scope.** Hangar does not become an authorization server. It never issues tokens for upstreams itself; it only obtains them.

## Alternatives Considered

### 1. Forward the caller's token upstream

- **Rejected**: it is impossible for a DPoP-bound token. For any other token it hands the upstream a token that works at Hangar, which the upstream could replay as the caller. The MCP authorization specification forbids passing a token through.

### 2. Accept a DPoP-bound token as a bearer token

- **Rejected**: it removes the sender constraint the issuer asked for.

### 3. Hangar mints upstream tokens itself

- **Rejected**: it would make Hangar an authorization server, holding signing keys every upstream must trust.

### 4. Workload identity first

- **Rejected** as the first step: it removes static secrets but carries no caller identity upstream, which is the gap the Enterprise interest group names. It is built second.

### 5. Record only termination and proof of possession, and add outbound modes as each proposal is accepted

- **Rejected**: Hangar would offer no answer to the handoff gap the Enterprise interest group names until the proposals settle, and each mode would be designed alone.

### 6. Fall back to the service credential when a caller has no token to exchange

- **Rejected**: every caller without a token would reach the upstream with Hangar's authority, the shared authority this record exists to end.

## References

- mcp-hangar/mcp-hangar#1896 (epic), mcp-hangar/mcp-hangar-operator#223
- RFC 9449 (DPoP), RFC 8693 (token exchange), RFC 7523 (JWT bearer), RFC 8705 (mTLS-bound tokens), RFC 8707 (resource indicators)
- SEP-1932 (DPoP profile for MCP), SEP-1933 (workload identity federation); MCP roadmap, 2026-08-22
- [ADR-016](ADR-016-approval-resolution-chokepoint.md), [ADR-020](ADR-020-high-availability.md), [ADR-021](ADR-021-config-file-endpoints-outside-the-ssrf-policy.md), [ADR-028](ADR-028-the-front-door-invoke-gate-is-the-tool-access-policy.md), [ADR-030](ADR-030-an-upstream-is-pinned-by-its-key-at-the-connection.md), [ADR-032](ADR-032-configuration-is-one-typed-model-strict-in-3-0-0.md)
- `auth/infrastructure/jwt_authenticator.py`, `auth/config.py`, `auth/bootstrap.py`, `domain/value_objects/security.py`, `http_client.py`, all in the mcp-hangar 2.41.0 wheel
