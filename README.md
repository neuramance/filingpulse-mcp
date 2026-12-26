# Neuramance FilingPulse MCP Server

[![FilingPulse MCP connector](https://glama.ai/mcp/connectors/com.neuramance.filingpulse/signals/badges/score.svg)](https://glama.ai/mcp/connectors/com.neuramance.filingpulse/signals)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Neuramance%20FilingPulse&connectorUrl=https%3A%2F%2Ffilingpulse.neuramance.com%2Fmcp)

**Neuramance FilingPulse** is a live, remote **Streamable HTTP MCP server** and **REST API** for any US ticker's **SEC EDGAR 8-K/10-Q/10-K filings**, **FINRA Reg SHO CNMS daily short volume**, and **Brier-calibrated public-domain macro swing signals** — backed by live `PaperOnly` walk-forward verification telemetry.

- **Hosted MCP Endpoint:** `https://filingpulse.neuramance.com/mcp`
- **Live Dashboard & Docs:** https://filingpulse.neuramance.com/
- **Official MCP Registry ID:** `com.neuramance.filingpulse/signals`
- **Glama Connector Listing (Rated A):** https://glama.ai/mcp/connectors/com.neuramance.filingpulse/signals
- **MCP Discovery Manifest:** https://filingpulse.neuramance.com/.well-known/mcp.json
- **OpenAPI 3.1 Spec:** https://filingpulse.neuramance.com/openapi.json
- **LLMs Context:** https://filingpulse.neuramance.com/llms.txt

## Try Online Before Installing (Glama Connector)

Browse all 5 live tool definitions, inspect the Glama quality score (`A`), and test the endpoint online with MCP Inspector via our [Glama MCP connector listing](https://glama.ai/mcp/connectors/com.neuramance.filingpulse/signals).

## Quick Start (Permanent Free Tier — No Signup or API Key Required)

### Claude Code (1-Line CLI)

```sh
claude mcp add --transport http filingpulse https://filingpulse.neuramance.com/mcp
```

### Claude.ai (1-Click Custom Connector)

Click **[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Neuramance%20FilingPulse&connectorUrl=https%3A%2F%2Ffilingpulse.neuramance.com%2Fmcp)** or paste `https://filingpulse.neuramance.com/mcp` in Settings -> Connectors.

### Claude Desktop / Cursor / Windsurf / Antigravity

```json
{
  "mcpServers": {
    "filingpulse": {
      "url": "https://filingpulse.neuramance.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "filingpulse": {
      "type": "http",
      "url": "https://filingpulse.neuramance.com/mcp"
    }
  }
}
```

### Pro Tier Authentication (`300 req/min` — 20x Free)

```json
{
  "mcpServers": {
    "filingpulse": {
      "url": "https://filingpulse.neuramance.com/mcp",
      "headers": {
        "Authorization": "Bearer fp_live_YOUR_API_KEY"
      }
    }
  }
}
```

## MCP Tools (v0.3.0 — 5 Live Tools)

| Tool | Parameters | Description |
|---|---|---|
| `lookup_sec_8k` | `symbol: string`, `limit?: integer (1-20)` | Live on-demand SEC EDGAR lookup for any US ticker returning the latest 8-K, 10-Q, and 10-K filings with item codes, filing/report dates, accession numbers, and exact SEC EDGAR URLs. |
| `lookup_finra_short_volume` | `symbol: string`, `days?: integer (1-20)` | Live on-demand FINRA Reg SHO CNMS daily short volume lookup for any US equity or ETF returning daily short volume, exempt volume, total volume, and `short_ratio`. |
| `get_calibrated_intel_signals` | `symbol?: string`, `limit?: integer (1-100)` | Read Brier-calibrated, anti-chase gated US public-domain swing signals. |
| `get_brier_leaderboard` | none | Read live forward Brier score, hit rate, payoff ratio, and Rank IC per signal source. |
| `get_cybernetics_state` | none | Read live `PaperOnly` arena scoreboard, walk-forward DSR, and CPCV/PBO verification telemetry. |

## Live REST & MCP Examples (Verified Output)

### 1. Any US Ticker SEC EDGAR 8-K Lookup

```sh
curl -s "https://filingpulse.neuramance.com/v1/edgar/8k?symbol=TSLA&limit=2" | jq .
```

```json
{
  "symbol": "TSLA",
  "cik": "0001318605",
  "company_name": "Tesla, Inc.",
  "source": "sec_edgar_live",
  "public_domain_only": true,
  "filing_count": 2,
  "filings": [
    {
      "form": "8-K",
      "filing_date": "2026-12-07",
      "items": ["8.01"],
      "accession_number": "0001628280-26-077532",
      "url": "https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm"
    }
  ]
}
```

### 2. Any US Ticker FINRA Reg SHO Daily Short Volume

```sh
curl -s "https://filingpulse.neuramance.com/v1/finra/short?symbol=TSLA&days=3" | jq .
```

```json
{
  "symbol": "TSLA",
  "source": "finra_regsho_cnms_live",
  "public_domain_only": true,
  "days_returned": 3,
  "avg_short_ratio": 0.4741,
  "records": [
    {
      "date": "2026-12-24",
      "short_volume": 3152081.94,
      "total_volume": 6566658.42,
      "short_ratio": 0.4800,
      "market": "B,Q,N"
    }
  ]
}
```

### 3. MCP JSON-RPC 2.0 Verification

```sh
curl -s https://filingpulse.neuramance.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | jq '.result.tools[].name'
```

## REST Endpoints

- `GET /v1/edgar/8k?symbol=NVDA&limit=5` — Live SEC EDGAR 8-K/10-Q/10-K lookup for any US ticker.
- `GET /v1/finra/short?symbol=NVDA&days=5` — Live FINRA Reg SHO CNMS daily short volume ratio for any US ticker.
- `GET /v1/signals/summary` — Macro stress, regime veto, gross risk scale, and top signals.
- `GET /v1/signals/intel` — Full active signal slate with conviction, confidence, horizon, and sources.
- `GET /v1/signals/brier` — Forward out-of-sample Brier and Rank IC calibration leaderboard.
- `GET /v1/state` — `PaperOnly` arena and walk-forward verification telemetry.
- `GET /health` — Service health and execution mode (`PaperOnly`).

## Pricing Tiers

| Tier | Rate Limit | Auth | Price |
|---|---|---|---|
| **Free** | `15 req/min` (permanent, no credit card) | None required | `$0/mo` |
| **Pro** | `300 req/min` (20x Free) | `Authorization: Bearer fp_live_...` | [`$49/mo` via Stripe](https://buy.stripe.com/3cIbJ020P2Zf7io4KAeUU00) |

Pro API keys are provisioned automatically upon Stripe Checkout completion (claimed instantly via `/checkout/success?session_id=...`) and revoked automatically on subscription cancellation.

## Data Honesty, Attribution & Disclaimer

- **Operated by Neuramance, LLC** (`https://filingpulse.neuramance.com`, independent of any unrelated services sharing a similar name).
- **Public-domain sources only:** SEC EDGAR filings, FINRA Reg SHO CNMS daily short volume, FRED macro series, and CFTC COT positioning. Zero OPRA or licensed exchange feed redistribution.
- **Strict `PaperOnly` telemetry:** Informational research analytics only, not investment advice. Historical and paper performance do not guarantee future returns.
