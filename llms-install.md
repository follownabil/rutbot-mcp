# Installing the Rutbot MCP server

Rutbot is a hosted (remote) MCP server. There is nothing to clone, build or run locally.

1. Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "rutbot": {
      "url": "https://rutbot.app/mcp",
      "type": "streamableHttp"
    }
  }
}
```

2. On first use the client opens a browser window: the user signs in to Rutbot (free account at https://rutbot.app/en) and approves access for one site. No API key or environment variable is needed; the client handles OAuth.
3. If the client cannot do OAuth, the user can create a key in Rutbot (Dashboard > connect an agent) and send it as `Authorization: Bearer rbk_...`.
4. Check the connection by calling the `get_site` tool. If it says there is no audit yet, the user runs the site audit at https://rutbot.app/dashboard?s=health.
