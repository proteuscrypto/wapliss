# Wapliss MCP config snippets

Copy the file for your client. All of them point to the hosted Wapliss MCP server `https://wapliss.com/mcp/v1` (Streamable HTTP, OAuth 2.1). The first call opens the browser to authorize your WhatsApp account.

| Client | File | Where it goes |
| --- | --- | --- |
| Claude Code | [`claude-code.sh`](claude-code.sh) | Run the command once |
| Cursor and most JSON-based clients | [`cursor-mcp.json`](cursor-mcp.json) | `~/.cursor/mcp.json` |
| VS Code / GitHub Copilot | [`vscode-mcp.json`](vscode-mcp.json) | `.vscode/mcp.json` |
| Claude (web, desktop, mobile), ChatGPT | — | Add a custom connector with `https://wapliss.com/mcp` (see the main [README](../README.md#connect-your-assistant)) |

Clients without OAuth: create a personal API key in the Wapliss dashboard (Settings → API keys) and send it as `Authorization: Bearer wp_live_…`.
