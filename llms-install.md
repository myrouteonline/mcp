# Installation guide for AI agents

This is a **remote, hosted** MCP server. Do **not** clone, build, or run any code from this repository — there is no local server implementation here.

## How to add it

The server lives at:

```
https://planner.myrouteonline.com/ws_api_ai/mcp
```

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

OAuth 2.0 with PKCE is handled automatically by the client. On first use, a browser window will open for the user to sign in to MyRouteOnline. There are **no API keys** to ask the user for.

## Verification

After install, ask the assistant: *"List the MyRouteOnline tools."* It should report:
`getOneTimeCode`, `startOptimization`, `checkOptimization`, `emailResults`.
