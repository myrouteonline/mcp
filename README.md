# MyRouteOnline MCP Server

> Multi-stop route optimization, navigation links, and email delivery — powered by [MyRouteOnline](https://www.myrouteonline.com).

This is a **remote, hosted** Model Context Protocol (MCP) server. There is nothing to install or run locally — you connect your MCP client directly to our HTTPS endpoint and authenticate via OAuth 2.0.

---

## Features

- 🗺️ **Optimize multi-stop routes** (3+ addresses) for shortest driving time or distance
- 🧭 **Generate turn-by-turn navigation links** for Google Maps, Waze, and Apple Maps
- 📧 **Email optimized routes** directly to drivers or dispatchers
- 🔐 **OAuth 2.0 with PKCE** — no API keys to copy/paste
- ⚡ **Asynchronous optimization** — start a job, poll for results

## Tools

| Tool | Description |
|------|-------------|
| `getOneTimeCode` | Request a one-time authentication code via email (only on `/ws_api_ai/mcp`, for agents that cannot open a sign-in page) |
| `startOptimization` | Start route optimization for 3+ addresses; returns a job token |
| `checkOptimization` | Check job status and retrieve the optimized route, travel times, distances, and navigation links |
| `emailResults` | Email the optimized route (with navigation links) to a recipient |

## Endpoints

| Purpose | URL |
|---------|-----|
| MCP endpoint (HTTP transport) | `https://planner.myrouteonline.com/ws_api_ai/mcp/oauth` |
| MCP endpoint for agents that cannot open a sign-in page (uses `getOneTimeCode`) | `https://planner.myrouteonline.com/ws_api_ai/mcp` |
| Discovery manifest | `https://www.myrouteonline.com/.well-known/mcp.json` |
| OAuth metadata | `https://planner.myrouteonline.com/ws_api_ai/oauth2/.well-known/oauth-authorization-server` |

---

## Installation

### Claude Desktop / Claude.ai

Add a custom connector pointing at:

```
https://planner.myrouteonline.com/ws_api_ai/mcp/oauth
```

For the OAuth client, choose **Automatic registration (DCR)**, and under **Other options** turn on **Sign in when needed**. Claude will walk you through the sign-in flow on first use.

### Cursor / Windsurf / Other MCP clients with remote-server support

```json
{
  "mcpServers": {
    "myrouteonline": {
      "url": "https://planner.myrouteonline.com/ws_api_ai/mcp"
    }
  }
}
```

### Clients that only support stdio (e.g. older Claude Desktop versions)

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as a bridge:

```json
{
  "mcpServers": {
    "myrouteonline": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://planner.myrouteonline.com/ws_api_ai/mcp"]
    }
  }
}
```

---

## Authentication

The server uses **OAuth 2.0 with PKCE**. Dynamic client registration is supported, so most MCP clients will handle the entire flow automatically — you'll just see a browser window asking you to sign in to MyRouteOnline.

| OAuth field | Value |
|-------------|-------|
| Authorization URL | `https://planner.myrouteonline.com/ws_api_ai/oauth2/authorize` |
| Token URL | `https://planner.myrouteonline.com/ws_api_ai/oauth2/token` |
| Registration URL | `https://planner.myrouteonline.com/ws_api_ai/oauth2/register` |
| PKCE | Required |

---

## Example prompts

Once connected, try asking your AI assistant:

- *"Optimize this delivery route: 123 Main St NYC, 456 Broadway NYC, 789 5th Ave NYC, 100 Wall St NYC."*
- *"Plan the shortest driving route through these 8 stops and email it to driver@example.com."*
- *"Give me Waze links for each leg of yesterday's optimized route."*

---

## Use cases

- Field service dispatch
- Last-mile delivery planning
- Multi-stop sales call routing
- Personal trip planning across multiple destinations

## Limits

- Minimum 3 addresses per optimization
- Free and paid tiers available — see [pricing](https://www.myrouteonline.com/pricing)

## Support

- 📧 Email: support@myrouteonline.com
- 📚 API documentation: https://www.myrouteonline.com/features/api-route-planning-optimization
- 🌐 Website: https://www.myrouteonline.com

## License

This documentation repository is published under the MIT License — see [LICENSE](LICENSE).
The MyRouteOnline service itself is governed by the [MyRouteOnline Terms of Service](https://www.myrouteonline.com/terms-of-service).
