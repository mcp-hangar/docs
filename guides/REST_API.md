# REST API

MCP Hangar exposes a full REST API alongside the MCP protocol layer. The API is mounted at `/api/` when running in HTTP mode and provides CRUD operations, real-time WebSocket streams, and operational endpoints.

## Quick Start

Start Hangar in HTTP mode:

```bash
mcp-hangar serve --http --host 127.0.0.1 --port 8000
```

The REST API is available at `http://localhost:8000/api/`.

**Collection endpoints carry a trailing slash.** `/api/mcp_servers` answers a
`307` to `/api/mcp_servers/`; `curl` does not follow it without `-L` (a `307`
keeps the method and body, so a `POST` followed with `-L` arrives intact). Use
the trailing slash to skip the redirect. The same holds for `/api/groups/`,
`/api/tools/`, `/api/config/` and `/api/system/`.

```bash
# List all mcp_servers
curl http://localhost:8000/api/mcp_servers/

# Get system info
curl http://localhost:8000/api/system/

# Start a mcp_server
curl -X POST http://localhost:8000/api/mcp_servers/math/start
```

## Authentication

When authentication is enabled, pass your API key in the `X-API-Key` header:

```bash
curl -H "X-API-Key: mcp_your_key_here" http://localhost:8000/api/mcp_servers/
```

See the [Authentication guide](AUTHENTICATION.md) for setup instructions.

## Endpoints Overview

Endpoints return JSON (a path or method the API does not serve gets the
framework's plain-text `404`/`405` when authentication is off). Domain errors
use a nested envelope; the status is
in the HTTP status line, not the body:

```json
{
  "error": {
    "code": "McpServerNotFoundError",
    "message": "McpServer not found: unknown",
    "details": null
  }
}
```

Every route requires a permission when authentication is enabled; the
[reference](../reference/rest-api.md#required-permissions) lists which.

### MCP servers

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/mcp_servers` | List all MCP servers (optional `?state=ready` filter) |
| `POST` | `/api/mcp_servers` | Create a new MCP server; a non-`remote` one also needs `mcp_servers:local_launch` (2.34.2+) |
| `GET` | `/api/mcp_servers/{id}` | Get MCP server details |
| `PUT`/`PATCH` | `/api/mcp_servers/{id}` | Update MCP server configuration |
| `DELETE` | `/api/mcp_servers/{id}` | Delete a MCP server (stops it first); `409 declared_in_config` for a server the configuration declares (2.26.0+) |
| `POST` | `/api/mcp_servers/{id}/start` | Start a MCP server |
| `POST` | `/api/mcp_servers/{id}/stop` | Stop a MCP server |
| `POST` | `/api/mcp_servers/{id}/block` | Block a MCP server |
| `GET` | `/api/mcp_servers/{id}/tools` | List MCP server tools |
| `GET` | `/api/mcp_servers/{id}/health` | Get health status |
| `GET` | `/api/mcp_servers/{id}/logs` | Get buffered log lines (`?lines=100`) |
| `GET` | `/api/mcp_servers/{id}/tools/history` | Tool invocation history |
| `DELETE` | `/api/mcp_servers/{id}/peer_identity` | Forget a deleted key-pinned server's peer-key name |

### Sessions

| Method | Path | Description |
| -------- | ------ | ------------- |
| `POST` | `/api/sessions/{id}/suspend` | Suspend a session |
| `DELETE` | `/api/sessions/{id}/suspend` | Resume (unsuspend) a session |

### Tools

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/tools` | List all tools aggregated across MCP servers |

### Groups

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/groups` | List all MCP server groups |
| `POST` | `/api/groups` | Create a new group |
| `GET` | `/api/groups/{id}` | Get group details |
| `PUT` | `/api/groups/{id}` | Update group configuration |
| `DELETE` | `/api/groups/{id}` | Delete a group |
| `POST` | `/api/groups/{id}/rebalance` | Trigger group rebalance |
| `POST` | `/api/groups/{id}/members` | Add a member to the group |
| `DELETE` | `/api/groups/{id}/members/{member_id}` | Remove a member |

A caller whose principal has a `tenant_id` gets its own view of a group from the two `GET` routes: see [a tenant's view of a group](../reference/tools.md#hangar_list).

### Discovery

> **Note:** All discovery endpoints return 404 when no `discovery:` block is configured.
> See the [Discovery guide](DISCOVERY.md) for setup.

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/discovery/sources` | List discovery sources |
| `POST` | `/api/discovery/sources` | Register a new source |
| `PUT` | `/api/discovery/sources/{id}` | Update a source |
| `DELETE` | `/api/discovery/sources/{id}` | Remove a source |
| `POST` | `/api/discovery/sources/{id}/scan` | Trigger immediate scan |
| `PUT` | `/api/discovery/sources/{id}/enable` | Enable/disable a source |
| `GET` | `/api/discovery/pending` | List MCP servers pending approval |
| `GET` | `/api/discovery/quarantined` | List quarantined MCP servers |
| `POST` | `/api/discovery/approve/{name}` | Approve a quarantined or pending MCP server |
| `POST` | `/api/discovery/reject/{name}` | Reject a quarantined or pending MCP server |

### Configuration

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/config` | Get the durable server records, secrets redacted, commands without their arguments |
| `POST` | `/api/config/reload` | Trigger hot-reload from disk |
| `POST` | `/api/config/export` | Export current state as YAML; a command is its program and `argument_count`, so it is not a backup |
| `POST` | `/api/config/backup` | Create a rotating config backup |
| `GET` | `/api/config/diff` | Diff on-disk vs in-memory configuration, secrets and arguments left out |

### System

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/system` | System info (uptime, version, metrics summary) |
| `GET` | `/api/system/me` | Current authenticated principal info |

### L7 Egress Policy

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/mcp_servers/{id}/l7_policy` | Read the attached L7 egress policy |
| `POST`/`PUT` | `/api/mcp_servers/{id}/l7_policy` | Push a compiled L7 egress policy for a server (operator → core) |
| `DELETE` | `/api/mcp_servers/{id}/l7_policy` | Clear the L7 egress policy |

### Admin Tools

| Method | Path | Description |
| -------- | ------ | ------------- |
| `POST` | `/api/admin/tools/{server}/{tool}/withdraw` | Withdraw a tool |
| `POST` | `/api/admin/tools/{server}/{tool}/restore` | Restore a withdrawn tool |
| `GET` | `/api/admin/tools/pins?tool=NAME` | A tool's pin history |

### Auth Management

| Method | Path | Description |
| -------- | ------ | ------------- |
| `POST` | `/api/auth/keys` | Create an API key |
| `GET` | `/api/auth/keys` | List API keys |
| `DELETE` | `/api/auth/keys/{key_id}` | Revoke an API key |
| `GET` | `/api/auth/roles` | List roles |
| `POST` | `/api/auth/roles` | Create a custom role |
| `GET` | `/api/auth/roles/all` | List all roles (including built-in) |
| `POST` | `/api/auth/roles/assign` | Assign a role to a principal |
| `DELETE` | `/api/auth/roles/revoke` | Revoke a role from a principal |
| `GET` | `/api/auth/roles/{role_name}` | Get role details |
| `DELETE` | `/api/auth/roles/{role_name}` | Delete a custom role |
| `PATCH` | `/api/auth/roles/{role_name}` | Update a custom role |
| `GET` | `/api/auth/principals` | List principals |
| `GET` | `/api/auth/principals/roles` | Get roles for a principal |
| `GET` | `/api/auth/permissions` | List all permissions |
| `POST` | `/api/auth/check-permission` | Check if a principal has permission |
| `GET` | `/api/auth/policies/{scope}/{target_id}` | Get tool access policy |
| `POST` | `/api/auth/policies/{scope}/{target_id}` | Set tool access policy |
| `DELETE` | `/api/auth/policies/{scope}/{target_id}` | Clear tool access policy |

### Approvals

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/api/approvals` | List approval requests |
| `GET` | `/api/approvals/{id}` | Get an approval request |
| `POST` | `/api/approvals/{id}/resolve` | Resolve an approval request (requires `approval:resolve`) |

### Health Probes and Metrics

These endpoints are outside the `/api/` prefix and skip authentication:

| Method | Path | Description |
| -------- | ------ | ------------- |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe |
| `GET` | `/health/startup` | Startup probe |
| `GET` | `/metrics` | Prometheus metrics |
| `GET` | `/.well-known/oauth-protected-resource` | OAuth protected-resource metadata (`404` without an OIDC issuer) |

### WebSockets

| Path | Description |
| ------ | ------------- |
| `/api/ws/events` | Real-time domain event stream (filterable); requires `audit:read`; `websockets` ships with `mcp-hangar` since 2.25.0 |

See the [WebSockets guide](WEBSOCKETS.md) for connection details.

## Examples

### Create a MCP Server

```bash
curl -X POST http://localhost:8000/api/mcp_servers/ \
  -H "Content-Type: application/json" \
  -d '{
    "mcp_server_id": "my-llm",
    "mode": "subprocess",
    "command": ["python", "-m", "llm_server"],
    "idle_ttl_s": 600,
    "description": "LLM inference mcp_server"
  }'
```

```json
{"mcp_server_id": "my-llm", "created": true}
```

With authentication on, registering a `subprocess` or container server needs
`mcp_servers:local_launch` as well as `mcp_servers:write` (2.34.2+): `admin`
and `provider-admin` hold it, `developer` gets `403`. A `remote` server needs
only `mcp_servers:write`.

### Create a Group with Members

```bash
# Create group
curl -X POST http://localhost:8000/api/groups/ \
  -H "Content-Type: application/json" \
  -d '{
    "group_id": "llm-pool",
    "strategy": "round_robin",
    "min_healthy": 1
  }'

# Add members
curl -X POST http://localhost:8000/api/groups/llm-pool/members \
  -H "Content-Type: application/json" \
  -d '{"member_id": "my-llm", "weight": 1, "priority": 1}'
```

### Export and Diff Configuration

```bash
# Export current state
curl -X POST http://localhost:8000/api/config/export

# See what changed vs disk
curl http://localhost:8000/api/config/diff
```

### Register a Discovery Source

```bash
curl -X POST http://localhost:8000/api/discovery/sources \
  -H "Content-Type: application/json" \
  -d '{
    "source_type": "docker",
    "mode": "additive",
    "enabled": true,
    "config": {"socket_path": "/var/run/docker.sock"}
  }'
```

## CORS

CORS is configured via environment variables:

| Variable | Default | Description |
| ---------- | --------- | ------------- |
| `MCP_CORS_ORIGINS` | `http://localhost:5173` | Allowed origins (comma-separated) |
| `MCP_CORS_CREDENTIALS` | `false` | Allow credentials (requires explicit non-wildcard origins) |

For production, restrict origins to your dashboard URL:

```bash
export MCP_CORS_ORIGINS="https://dashboard.example.com"
```

## Error Handling

Domain exceptions map to HTTP status codes -- for example
`McpServerNotFoundError` is `404`, `ValidationError` `422`, `AccessDeniedError`
`403` and `RateLimitExceeded` `429`; anything unmapped is `500`. The nested
envelope carries `error.code` (the exception class name), `error.message` and
`error.details`. Authentication failures and request-body checks use flat
shapes instead. The [reference](../reference/rest-api.md) has the full status
map and every shape.

## Full Reference

For complete request/response schemas, see the [REST API Reference](../reference/rest-api.md).
