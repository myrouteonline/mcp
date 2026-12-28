# MyRouteOnline MCP Server

> Multi-stop route optimization, navigation and delivery-tracking links, and email delivery — powered by [MyRouteOnline](https://www.myrouteonline.com).

This is a **remote, hosted** Model Context Protocol (MCP) server. There is nothing to install or run locally — you connect your MCP client directly to our HTTPS endpoint.

**Free to try, no account needed:** optimize routes of up to 6 addresses right away. Create a free account only when you want larger routes, to email a route or to track deliveries.

**The whole route in one service:** plan it in your AI assistant, navigate with the MyRoute driver app, and follow the deliveries, with proof of delivery. You pay per unique address, not per driver.

---

## Features

- 🗺️ **Optimize multi-stop routes** (3 to 1,000 addresses) for shortest driving time or distance
- 🧭 **Generate turn-by-turn navigation links** for Google Maps, Waze, and Apple Maps
- 📧 **Email optimized routes** directly to drivers or dispatchers
- 📦 **Delivery-tracking page**: follow the deliveries while the driver is on the road, with proof of delivery
- 🖨️ **Printable map** and directions
- ✏️ **Web planner link**: keep editing the route in the browser
- 🔐 **OAuth 2.0 with PKCE** — no API keys to copy/paste
- ⚡ **Asynchronous optimization** — start a job, poll for results

## Pricing

Pay per unique address, with unlimited drivers. There are no per-driver or per-seat fees.

- **Up to 6 addresses:** free, no account needed
- **More than 6 addresses:** 1 credit per unique address. The same address is free to reuse within 30 days
- **New accounts:** 20 free address credits, no credit card
- **Paid plans:** for example, 50 credits for $19/month, or $24 pay-as-you-go. See [all plans](https://www.myrouteonline.com/pricing)

## Tools

| Tool | Description |
|------|-------------|
| `route_optimize` | Start route optimization for a list of addresses, for one driver or several; returns a job token |
| `route_getStatus` | Check job status and retrieve the optimized route, travel times, distances, and navigation links |
| `route_getNavigationLink` | Get each route's mobile navigation link, which opens the route in the MyRoute driver assistant app on a smartphone |
| `route_getTrackingLink` | Get each route's delivery-tracking page, which tracks the deliveries while the driver is on the road and shows proof of delivery (needs sign-in) |
| `route_getPrintableMap` | Get each route's printable map and directions |
| `route_getWebPlannerLink` | Get the link that opens the route in the MyRouteOnline web planner, for further editing |
| `route_email` | Email the optimized route (with navigation links) to a recipient (needs sign-in) |
| `account_signIn` | Connect the chat to the user's MyRouteOnline account (the app opens the sign-in page) |
| `account_signOut` | Sign out: disconnect the chat from the user's account |
| `account_getDetails` | Get the name and email of the signed-in account |
| `account_signInWithCode` | Sign in with a one-time code emailed to the user, for agents that cannot open a sign-in page (not on the ChatGPT and Claude plugin links) |

The tools' old names (`startOptimization`, `checkOptimization`, `emailResults`, `getUserDetails`, `signIn`, `signOut`) still work for now, and will be removed in a future update.

## Endpoints

| Purpose | URL |
|---------|-----|
| MCP endpoint (HTTP transport) | `https://planner.myrouteonline.com/ws_api_ai/mcp` |
| Discovery manifest | `https://www.myrouteonline.com/.well-known/mcp.json` |
| OAuth metadata | `https://planner.myrouteonline.com/ws_api_ai/oauth2/.well-known/oauth-authorization-server` |

---

## Installation

### Claude Desktop / Claude.ai

**[➕ Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MyRouteOnline&connectorUrl=https%3A%2F%2Fplanner.myrouteonline.com%2Fws_api_ai%2Fmcp)** — confirm, and start planning.

Or add a custom connector yourself, with Claude's default settings:

```
https://planner.myrouteonline.com/ws_api_ai/mcp
```

### Claude Code

```bash
claude mcp add --transport http myrouteonline https://planner.myrouteonline.com/ws_api_ai/mcp
```

### ChatGPT (on the web; Business, Enterprise and Edu plans)

1. Go to **Plugins**, click **+**, then **Add custom MCP server**.
2. For the name, enter `MyRouteOnline`.
3. Under **Connection**, enter `https://planner.myrouteonline.com/ws_api_ai/mcp`
4. For authentication, choose **OAuth**.
5. Check **I understand and want to continue**, then click **Create as a plugin**.

In a Business workspace, an admin or owner adds it, or gives you permission to.

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "myrouteonline": {
      "type": "http",
      "url": "https://planner.myrouteonline.com/ws_api_ai/mcp"
    }
  }
}
```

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

You don't need to sign in to optimize routes of up to 6 addresses. For larger routes, to email a route or to track deliveries, your AI assistant opens the MyRouteOnline sign-in page. If it can't open one, it can sign you in with a 6-digit code we email you (`account_signInWithCode`). New users create a free account on the same page: no credit card, and 20 free address credits.

Sign-in uses **OAuth 2.0 with PKCE**. Dynamic client registration is supported, so most MCP clients handle the entire flow automatically.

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
- Up to 6 addresses: free, no account needed
- More than 6 addresses: a MyRouteOnline account and address credits — see [Pricing](#pricing)

## Support

- 📧 Email: support@myrouteonline.com
- 📚 API documentation: https://www.myrouteonline.com/features/api-route-planning-optimization
- 🌐 Website: https://www.myrouteonline.com

## License

This documentation repository is published under the MIT License — see [LICENSE](LICENSE).
The MyRouteOnline service itself is governed by the [MyRouteOnline Terms of Service](https://www.myrouteonline.com/terms-of-service).
