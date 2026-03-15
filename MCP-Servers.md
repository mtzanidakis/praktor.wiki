# MCP Servers

Connect agents to external tools via the Model Context Protocol. Supports **stdio** (local commands) and **HTTP** transports.

In Mission Control, go to the agent's **Extensions** tab, add an MCP server, and configure the JSON:

**HTTP server** (e.g., [Context7](https://context7.com/)):
```json
{
  "type": "http",
  "url": "https://mcp.context7.com/mcp",
  "headers": { "CONTEXT7_API_KEY": "secret:context7-api-key" }
}
```

**Stdio server:**
```json
{
  "type": "stdio",
  "command": "some-tool",
  "args": ["--flag"],
  "env": { "API_KEY": "secret:some-api-key" }
}
```

Secret references (`secret:name`) in `env` and `headers` values are resolved from the vault at container start. Stdio commands that aren't already in `$PATH` are auto-installed via nix.

> MCP servers are injected at runtime via the SDK `query()` call. They won't appear in `claude mcp list` — but agents can use their tools during conversations.
