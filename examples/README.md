# Configuration examples

| File | Client | Auth |
| --- | --- | --- |
| [claude-desktop.md](claude-desktop.md) | Claude Desktop / Claude | OAuth (or `Authorization` request header) |
| [claude-code.mcp.json](claude-code.mcp.json) | Claude Code (`.mcp.json`) | Bearer header from `OHLC_API_KEY` |
| [cursor.mcp.json](cursor.mcp.json) | Cursor (`mcp.json`) | Bearer header from `OHLC_API_KEY` |
| [cursor.oauth.mcp.json](cursor.oauth.mcp.json) | Cursor (`mcp.json`) | OAuth |
| [chatgpt.md](chatgpt.md) | ChatGPT developer mode | OAuth |
| [windsurf.mcp_config.json](windsurf.mcp_config.json) | Windsurf (`mcp_config.json`) | Bearer header from `OHLC_API_KEY` |
| [generic.mcp.json](generic.mcp.json) | Any Streamable HTTP client | Bearer header |
| [generic.oauth.mcp.json](generic.oauth.mcp.json) | Any Streamable HTTP client with OAuth | OAuth |

All examples point to `https://api.ohlc.io/mcp`. Replace placeholders with your own key and never commit real keys.
