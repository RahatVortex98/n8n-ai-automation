# MCP with n8n: server, client, Claude Desktop

MCP (Model Context Protocol) is a standard way to plug tools into an AI. Build the tools once, and any MCP-capable app can use them.

| Role | In this repo |
|---|---|
| **Server** (offers tools, waits for requests) | [26 MCP server](../workflows/26-mcp-server-n8n-tools.json): MCP Server Trigger with Gmail, Sheets, Calendar and Calculator tools |
| **Client** (asks for the tools) | [27 MCP client chatbot](../workflows/27-mcp-client-chatbot.json): AI Agent with an MCP Client Tool node |
| **Host** (the app with the AI model) | n8n's AI Agent, or Claude Desktop |

Rule: one MCP Client node connects to one server. Use several client nodes to connect several servers.

## Setup
1. Create the server workflow: MCP Server Trigger, then attach tool nodes to its Tools input. **Publish** it.
2. Copy the trigger's **Production URL**. If n8n shows `localhost`, start n8n with `WEBHOOK_URL` set to your public (ngrok) URL.
3. Client workflow: add an **MCP Client Tool** to the agent and paste the server URL.
4. Claude Desktop: Customize/Plugins, Connectors, **Add custom connector**, paste the same URL. Then enable it with the **+** in a new chat.

## Lessons learned
- **Custom connectors run from Anthropic's cloud**, not from your PC, so `localhost` never works. Use a public HTTPS URL (ngrok for local n8n). Keep ngrok and n8n running.
- Custom connectors support no-auth or OAuth only, not a simple bearer token. Treat the long random URL as a secret and regenerate it if it leaks.
- `claude_desktop_config.json` was not used in the end (no Developer page in this Desktop version, Store install keeps files under `%LOCALAPPDATA%\Packages\Claude_*`).
- `404 webhook "POST ..." is not registered`: the server workflow is not published, n8n was restarted, or ngrok is down. Publish again.
- The ngrok free browser warning page only shows in a browser. Claude and n8n never see it. Open the n8n editor at `http://localhost:5678` instead.
- The Gmail tool's `sendTo` is fixed in the node. To let the model choose the recipient, use the "let the model define this parameter" option.
- Connect only a few tools per server; many tools confuse the model.

## Known leftovers in these exports
- The client has no system message and no memory yet.
- The Sheets append tool uses auto-map on an empty schema; map columns before relying on it.
- Personal IDs, emails, sheet IDs and the ngrok domain are replaced with placeholders.
