# OHLC.io MCP server

[![ohlc-io/ohlc-mcp MCP server](https://glama.ai/mcp/servers/ohlc-io/ohlc-mcp/badges/score.svg)](https://glama.ai/mcp/servers/ohlc-io/ohlc-mcp)

[![mcptry](https://mcptry.com/badge/io.ohlc/mcp)](https://mcptry.com/servers/io.ohlc/mcp)

Connect Claude, Cursor, ChatGPT, Windsurf and other [Model Context Protocol](https://modelcontextprotocol.io) clients to [OHLC.io](https://ohlc.io) stock market data: prices and bars, delayed quotes, fundamentals, dividends and splits, SEC filings, news and more.

| | |
| --- | --- |
| **Server URL** | `https://api.ohlc.io/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with dynamic client registration, or `Authorization: Bearer <OHLC_API_KEY>` |
| **Tools** | 70, all read-only |
| **Official MCP Registry** | [`io.ohlc/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=io.ohlc) |
| **Setup docs** | [ohlc.io/docs/mcp](https://ohlc.io/docs/mcp) |

> **Data delay:** Exchange quotes are delayed at least 15 minutes. OHLC.io does not provide real-time or consolidated SIP data. Daily bars are end-of-day values, and intraday bars are delayed. Do not present OHLC.io prices as live.

**Plan requirement:** MCP is included on the Developer, Pro, Commercial and Scale plans. The Free plan can call the REST API but not the MCP server (it receives `403 mcp-not-entitled`). Which datasets and how much history you can read still depends on your plan; for example, intraday bars and news need Pro or above. See [pricing](https://ohlc.io/pricing).

This repository contains setup instructions and copy-paste configuration examples. The MCP server itself is hosted by OHLC.io at `https://api.ohlc.io/mcp`; there is nothing to install or run locally.

## Authentication

- **OAuth 2.1 (recommended where supported).** The client opens a browser window, you sign in to OHLC.io and approve access to your workspace. No API key is copied, and OHLC.io supports dynamic client registration, so you do not need a client ID or secret.
- **API key.** For clients that support custom headers, create an API key in the [OHLC dashboard](https://ohlc.io/dashboard/keys) and send it as `Authorization: Bearer <OHLC_API_KEY>`. Reference the key from an environment variable where your client supports it, and keep it out of shared files and source control.

You can review and disconnect connected applications on the [MCP page](https://ohlc.io/docs/mcp) of your OHLC.io account.

## Setup

Copy-paste files for each client are in [`examples/`](examples).

### Claude Desktop and Claude (web)

Claude connects to remote servers as custom connectors, and Claude Desktop uses the same connectors.

1. Open **Customize → Connectors**, choose **+ Add**, then **Add custom connector**.
2. Name it `OHLC` and enter `https://api.ohlc.io/mcp` as the server URL. Leave the OAuth client ID and secret blank; if Claude asks how to register the client, choose **Register automatically**.
3. Click **Add**, then **Connect**. Sign in to OHLC.io and approve access.
4. In a conversation, open the **+** menu, choose **Connectors**, and make sure OHLC is enabled.

On Team and Enterprise plans, an owner adds the connector under **Organization settings → Connectors**.

To use an API key instead of OAuth, add a request header in the connector dialog: name `Authorization`, value `Bearer <OHLC_API_KEY>`.

See also: [Connect Claude to stock market data](https://ohlc.io/integrations/claude).

### Claude Code

```sh
claude mcp add --transport http ohlc https://api.ohlc.io/mcp
```

Then run `/mcp` inside Claude Code to sign in with OAuth. For a headless setup, use a bearer header instead ([examples/claude-code.mcp.json](examples/claude-code.mcp.json)):

```json
{
  "mcpServers": {
    "ohlc": {
      "type": "http",
      "url": "https://api.ohlc.io/mcp",
      "headers": {
        "Authorization": "Bearer ${OHLC_API_KEY}"
      }
    }
  }
}
```

### Cursor

Add OHLC.io to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project). With an API key ([examples/cursor.mcp.json](examples/cursor.mcp.json)):

```json
{
  "mcpServers": {
    "ohlc": {
      "url": "https://api.ohlc.io/mcp",
      "headers": {
        "Authorization": "Bearer ${env:OHLC_API_KEY}"
      }
    }
  }
}
```

For OAuth, omit `headers` ([examples/cursor.oauth.mcp.json](examples/cursor.oauth.mcp.json)) and complete the sign-in when Cursor prompts you:

```json
{
  "mcpServers": {
    "ohlc": {
      "url": "https://api.ohlc.io/mcp"
    }
  }
}
```

### ChatGPT

ChatGPT connects to custom remote MCP servers through **developer mode**, which OpenAI documents for Plus, Pro, Business, Enterprise and Education accounts on the web (not the free ChatGPT plan).

1. In ChatGPT on the web, open **Settings → Security and login** and turn on **Developer mode**.
2. Open the ChatGPT apps page and select the plus button to create a developer-mode app.
3. Name it `OHLC`, enter `https://api.ohlc.io/mcp` as the server URL, and choose **OAuth** authentication.
4. Sign in to OHLC.io when prompted and approve access. The app appears under Drafts in your app settings.
5. In a conversation, choose **Developer mode** from the plus menu and select the OHLC app.

If ChatGPT browses the web instead of calling a tool, name the app and tool: "Use the OHLC app's `get_eod_prices` tool for XNAS:AAPL from 2026-09-01 to 2026-09-30. Do not browse the web."

See also: [Use stock market data in ChatGPT](https://ohlc.io/integrations/chatgpt).

### Windsurf

Edit `~/.codeium/windsurf/mcp_config.json`. Windsurf uses `serverUrl` for remote servers and supports `${env:...}` interpolation in `headers` ([examples/windsurf.mcp_config.json](examples/windsurf.mcp_config.json)):

```json
{
  "mcpServers": {
    "ohlc": {
      "serverUrl": "https://api.ohlc.io/mcp",
      "headers": {
        "Authorization": "Bearer ${env:OHLC_API_KEY}"
      }
    }
  }
}
```

Newer Windsurf releases also accept `url` in place of `serverUrl`.

### Other clients

Use the generic Streamable HTTP configuration ([examples/generic.mcp.json](examples/generic.mcp.json)):

```json
{
  "mcpServers": {
    "ohlc": {
      "type": "http",
      "url": "https://api.ohlc.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_OHLC_API_KEY"
      }
    }
  }
}
```

Clients that support remote MCP OAuth can omit `headers` and sign in instead.

## Verify the connection

Save the server and refresh your client's tool list. You should see tools such as `get_quotes`, `get_eod_prices`, `get_news` and `get_api_documentation`. Try:

1. "Explain the OHLC quotes endpoint and its parameters."
2. "Get the latest available quote for XNAS:AAPL."

Opening `https://api.ohlc.io/mcp` in a browser is not a connection test; use an MCP client to initialize the server and list its tools.

## Tools

The server exposes **70 tools, all annotated read-only**: one tool per OHLC.io data endpoint, plus `get_api_documentation`. Data access depends on your plan and coverage.

### Documentation
| Tool | Description |
| --- | --- |
| `get_api_documentation` | Discover REST endpoints, read parameter and response schemas, and explain authentication, pagination, errors, limits and WebSocket behavior. Free of credits. |

### Prices, quotes and market activity
| Tool | Description |
| --- | --- |
| `get_eod_prices` | End-of-day OHLCV bars, with raw, split-adjusted or total-return adjustment |
| `get_intraday_bars` | Intraday OHLCV bars (5-minute and hourly for exchange listings), kept for 90 days |
| `get_bars` | Cross-asset bars for any instrument type |
| `get_quotes` | Latest delayed quote per symbol (at least 15 minutes delayed, never real-time) |
| `get_snapshot` | Delayed quote, latest and previous session bars, and change from the previous close |
| `get_trades` | Individual trade prints for one US stock or ETF within one past UTC day |
| `get_movers` | Biggest gainers or losers by percent change from the previous close |
| `screen_instruments` | Screen by market cap, valuation, dividend yield, price, volume, change, sector or exchange |

### Reference data
| Tool | Description |
| --- | --- |
| `search_symbols` | Ticker prefix search |
| `get_securities` | Security identity and symbol assignment at a point in time |
| `get_tickers` | List tickers across the universe, including delisted listings |
| `get_ticker_types` | US security type codes |
| `get_instruments` | Look up listings by ISIN, CUSIP, FIGI, CIK or LEI, or browse by asset type and exchange |
| `get_instruments_symbols` | Every ticker a listing has traded under |
| `get_instruments_identifiers` | External identifiers of a listing |
| `get_instruments_events` | Ticker and venue changes of a listing |
| `get_companies` | Find a company by name or read its profile |
| `get_peers` | Comparable companies |
| `get_exchanges` | Exchange reference data and trading conventions |
| `get_market_calendar` | Exchange sessions, holidays and early closes |
| `get_market_status` | Whether each exchange is open now |
| `get_conditions` | Trade and quote condition codes |

### Corporate actions and events
| Tool | Description |
| --- | --- |
| `get_corporate_actions` | Dividends, splits, spin-offs and other corporate actions |
| `get_dividends` | Dividend history, including split-adjusted amounts and frequency |
| `get_splits` | Splits, reverse splits and stock dividends |
| `get_ipos` | Upcoming and historical US IPOs |

### Fundamentals, filings and ownership
| Tool | Description |
| --- | --- |
| `get_financials_statements` | Income statements, balance sheets and cash flow statements |
| `get_financials_facts` | Individual facts as filed, by taxonomy concept |
| `get_financials_concepts` | Normalized financial concepts |
| `get_financials_metrics` | Valuation ratios, market cap, margins, growth and dividend metrics |
| `get_financials_metric_definitions` | Formulas and units of financial metrics |
| `get_financials_segments` | Revenue by segment, product line and geography |
| `get_share_statistics` | Shares outstanding, free float and ownership ratios |
| `get_short_interest` | Reported short interest |
| `get_short_volume` | Daily short sale volume |
| `get_filings` | SEC filings (10-K, 10-Q, 8-K and more) |
| `get_filings_sections` | Narrative sections of a filing |
| `get_filings_exhibits` | Exhibits of a filing |
| `get_ownership` | Reported holder positions |
| `get_insider_transactions` | Insider transactions from SEC Forms 4 and 5 |

### Analyst research
| Tool | Description |
| --- | --- |
| `get_earnings` | Upcoming and historical earnings, actuals, estimates and surprises |
| `get_estimates` | Consensus estimates |
| `get_analyst_ratings` | Analyst consensus snapshots |

### News
| Tool | Description |
| --- | --- |
| `get_news` | Financial news articles |
| `get_news_sentiment` | Daily or weekly news sentiment per instrument |

### Technical indicators
| Tool | Description |
| --- | --- |
| `get_indicators` | Moving averages, RSI, MACD and other indicators |
| `get_indicators_definitions` | Supported indicators and their parameters |

### Options, funds, indices, crypto and bonds
| Tool | Description |
| --- | --- |
| `get_options_contracts` | Option chains by underlying, expiration and strike |
| `get_options_quotes` | Latest option observations, open interest and Greeks |
| `get_options_bars` | Daily option OHLCV |
| `get_funds` | ETF and mutual fund profiles |
| `get_funds_holdings` | Fund holdings |
| `get_funds_allocations` | Fund allocations |
| `get_funds_returns` | US ETF market-price returns |
| `get_indices` | Equity indices |
| `get_indices_constituents` | Index members and weights |
| `get_crypto_assets` | Crypto asset metadata and supply |
| `get_bonds` | US corporate bond terms, latest price and yield |
| `get_bonds_yields` | Daily bond price and yield to maturity |

### Economy and specialist data
| Tool | Description |
| --- | --- |
| `get_economic_series` | Economic series catalog |
| `get_economic_observations` | Economic series over time |
| `get_economic_events` | Economic calendar releases |
| `get_economic_sovereign_ratings` | Sovereign credit ratings |
| `get_ratings_esg` | ESG scores |
| `get_analytics_risk` | Risk analytics computed from end-of-day prices |
| `get_congressional_trades` | US congressional securities transactions |
| `get_sanctions` | OFAC sanctions lists |

### Datasets
| Tool | Description |
| --- | --- |
| `get_datasets` | Which datasets your account can read |
| `get_datasets_coverage` | How far back a dataset goes for a symbol |

## Example prompts

- "Get the latest available quote for XNAS:AAPL and tell me its timestamp."
- "Chart NVDA's split-adjusted daily closes for 2024 and mark the split."
- "Compare the dividend history of JNJ and PEP over the last five years."
- "Which large-cap stocks were the biggest decliners in the last session?"
- "Summarize the risk factors section of Apple's latest 10-K."
- "Show AAPL's annual revenue and net income for the last five fiscal years."
- "How far back do daily prices for XNYS:KO go?"
- "Write a Python script that pages through /v2/eod for ten symbols and handles 429 errors."

## Credits and limits

Tool calls cost the same credits as the matching REST endpoint and share your account's daily credits and rate limits. Setup, tool discovery and `get_api_documentation` are free.

## Troubleshooting

- **401:** Reconnect the application (OAuth), or check the API key in your header.
- **403:** Check your plan and workspace access. MCP requires Developer or above. API-key connections also enforce key scopes and IP allowlists.
- **429:** Wait for the `Retry-After` interval. REST and MCP share account limits, including documentation calls.
- **Tools missing:** Refresh the server's tool list in your client.

## Official MCP Registry

The server is published in the official MCP Registry as **`io.ohlc/mcp`** (remote, Streamable HTTP, `https://api.ohlc.io/mcp`):

```sh
curl "https://registry.modelcontextprotocol.io/v0/servers?search=io.ohlc"
```

## Links

- MCP setup: [ohlc.io/docs/mcp](https://ohlc.io/docs/mcp)
- API documentation: [ohlc.io/docs](https://ohlc.io/docs)
- Pricing: [ohlc.io/pricing](https://ohlc.io/pricing)
- Support: [support@ohlc.io](mailto:support@ohlc.io)

## License

[MIT](LICENSE) © OHLC.io
