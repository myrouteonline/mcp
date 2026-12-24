# Installation guide for AI agents

This is a **remote, hosted** MCP server. Do **not** clone, build, or run any code from this repository — there is no local server implementation here.

## How to add it

The server lives at:

```
https://planner.myrouteonline.com/ws_api_ai/mcp
```

No account is needed to start: routes of up to 6 addresses are free without signing in.

For Claude, give the user the **Add to Claude** link from [README.md](README.md).

**If your client cannot open a browser sign-in page**, call `account_signInWithCode` with the user's MyRouteOnline email, then ask the user for the 6-digit code they receive, and call it again with the email and the code.

For clients that natively support remote MCP servers over HTTP (e.g. Claude Desktop, Cursor, Windsurf), add a new MCP server entry pointing at that URL. No command, no args, no env vars are needed.

For clients that only support `stdio` transport, use `mcp-remote` as a bridge:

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

## Authentication

Sign-in is needed only for routes of more than 6 addresses and for emailing a route. The client then opens the MyRouteOnline sign-in page, where new users can also create a free account (no credit card, 20 free address credits). OAuth 2.0 with PKCE is handled automatically by the client. There are **no API keys** to ask the user for.

## Verification

After install, ask the assistant: *"List the MyRouteOnline tools."* It should report:
the `route_` tools (`route_optimize`, `route_getStatus`, `route_getNavigationLink`, `route_getTrackingLink`, `route_getPrintableMap`, `route_getWebPlannerLink`, `route_email`) and the `account_` tools (`account_signIn`, `account_signOut`, `account_getDetails`, `account_signInWithCode`). For now it may also list the tools' old names (`startOptimization`, ...), which still work.
