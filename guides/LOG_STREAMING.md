# Log Streaming

MCP Hangar captures stderr output from subprocess, docker and container MCP servers and makes it available via REST API.

## Architecture

```mermaid
flowchart TD
    proc["MCP server process<br/>(stderr)"]
    reader["stderr-reader thread"]
    buffer["McpServerLogBuffer<br/>ring buffer, 1000 lines"]
    endpoint["GET /api/mcp_servers/{id}/logs"]
    api["REST API"]

    proc --> reader --> buffer --> endpoint --> api
```

Each MCP server gets a dedicated `McpServerLogBuffer` -- a thread-safe ring buffer holding the most recent 1000 log lines. A background reader thread continuously reads the MCP server's stderr and appends lines to the buffer. Each line is redacted before it is stored.

The error of a failed start does not repeat this output to the caller (2.44.0+). It gives a fixed text, the exit code and a suggestion; what the server printed, or answered `initialize` or `tools/list` with, is here.

## Redaction

- **The server's own values.** *Since 2.44.0* each argument value and each `env` value the server was given, of four characters or more, is replaced with `[REDACTED:<name>]`, where the name is that of the option or variable: `unknown option --token=[REDACTED:token]`. This holds for every value, a path or a mode included. A value under eight characters is replaced only where it stands as a word of its own.
- **Known shapes.** `api_key=` assignments, `Bearer` tokens, credentials in URLs, JWTs, and common provider key formats such as GitHub, Slack, Stripe, AWS and Google keys are replaced with `[REDACTED]`.

A secret that is neither is served as printed. That includes a variable the server inherits from the gateway's own environment in a shape the patterns do not know.

## Log Line Format

Each log line is stored as a `LogLine` value object:

```json
{
  "mcp_server_id": "math",
  "stream": "stderr",
  "content": "INFO: Server started on port 8080",
  "recorded_at": 1774260930.123456
}
```

`recorded_at` is the capture time in Unix epoch seconds.

## REST API

### Get buffered logs

```bash
GET /api/mcp_servers/{mcp_server_id}/logs?lines=100
```

Returns the most recent `lines` entries from the ring buffer (default 100, clamped to 1-1000; a value that is not an integer reads as 100). With authentication on, the caller needs `mcp_servers:read`.

**Response:**

```json
{
  "logs": [
    {"mcp_server_id": "math", "stream": "stderr", "content": "...", "recorded_at": 1774260930.12},
    {"mcp_server_id": "math", "stream": "stderr", "content": "...", "recorded_at": 1774260930.13}
  ],
  "mcp_server_id": "math",
  "count": 2
}
```

Returns an empty list if the MCP server exists but has written nothing to stderr yet, for example because it has not been started. Returns 404 if the MCP server is not registered.

## Configuration

Log capture is automatic for subprocess, docker and container MCP servers. No configuration is required. A remote server has no stderr to capture, and a container server started with `MCP_CONTAINER_INHERIT_STDERR=true` writes its stderr to the gateway's own instead.

| Behavior | Value |
| ---------- | ------- |
| Buffer size | 1000 lines per MCP server |
| Line length limit | None: a line is stored whole |
| Encoding | Text in the gateway's locale encoding (UTF-8 on most systems) |
| Redaction | The server's own argument and `env` values, and recognised secret patterns, before storage; see [Redaction](#redaction) |
| Capture source | stderr only (stdout is JSON-RPC) |
