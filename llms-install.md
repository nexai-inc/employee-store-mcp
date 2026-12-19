# Installing the Employee Store MCP server (for AI agents)

This is a remote, read-only MCP server. There is nothing to clone, build, install or run, and no API key.

- Name: `employee-store`
- URL: `https://employeestore.app/api/mcp`
- Transport: Streamable HTTP (stateless)
- Authentication: none

## Cline

Add this entry to `cline_mcp_settings.json` (keep any existing servers):

```json
{
  "mcpServers": {
    "employee-store": {
      "type": "streamableHttp",
      "url": "https://employeestore.app/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`"type": "streamableHttp"` is required; without it Cline falls back to SSE and the connection fails.

## Other clients

Use the client's remote/HTTP server option with the URL above. Examples for Claude Code, Codex, Cursor, VS Code and Gemini CLI are in [README.md](README.md#add-it-to-your-client).

## Check that it works

Ask: "Using employee-store, list the AI tool genres and how many tools each has." The `list_genres` tool should return 7 genres with counts.

If you get HTTP 429, wait about a minute (limit: 60 requests per minute per IP address).
