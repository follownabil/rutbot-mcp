# Installing the Rutbot MCP server

Rutbot is a hosted (remote) MCP server. There is nothing to clone, build or run locally.

1. Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "rutbot": {
      "url": "https://my.rutbot.app/mcp",
      "type": "streamableHttp"
    }
  }
}
```

2. On first use the client opens a browser window: the user signs in to Rutbot (free account at https://rutbot.app/en) and approves access for one workspace. No API key or environment variable is needed; the client handles OAuth.
3. If the client cannot do OAuth, the user can create a key in Rutbot (https://my.rutbot.app, Settings > API keys) and send it as `Authorization: Bearer <key>`.
4. Check the connection by calling the `list_projects` tool, which is free. If it returns no websites, the user adds one at https://my.rutbot.app.
