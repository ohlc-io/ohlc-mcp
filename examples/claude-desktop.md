# Claude Desktop

Claude Desktop connects to remote MCP servers through custom connectors rather than a local config file.

1. Open **Customize → Connectors**, choose **+ Add**, then **Add custom connector**.
2. Name: `OHLC`
3. Server URL: `https://api.ohlc.io/mcp`
4. OAuth client ID and secret: leave blank (choose **Register automatically** if asked).
5. Click **Add**, then **Connect**, sign in to OHLC.io and approve access.

API key alternative: in the connector dialog, add a request header named `Authorization` with the value `Bearer <OHLC_API_KEY>`.

Docs: https://ohlc.io/docs/mcp
