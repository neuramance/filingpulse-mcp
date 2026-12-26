# FilingPulse MCP Server

Brier-calibrated, anti-chase gated US equity and ETF swing signals synthesized strictly from public-domain sources (SEC EDGAR 8-K filings, FINRA daily short volume, FRED macro indicators, and CFTC positioning) — delivered over **Streamable HTTP MCP** and **REST**.

- **Hosted MCP Endpoint:** `https://filingpulse.neuramance.com/mcp`
- **MCP Discovery Manifest:** `https://filingpulse.neuramance.com/.well-known/mcp.json`
- **Official MCP Registry ID:** `com.neuramance.filingpulse/signals`
- **OpenAPI 3.1 Spec:** `https://filingpulse.neuramance.com/openapi.json`
- **Live Dashboard:** `https://filingpulse.neuramance.com/`
- **LLMs Context:** `https://filingpulse.neuramance.com/llms.txt`

## Quick Start (Zero API Key Required for Free Tier)

### Claude Desktop / Cursor / Windsurf

```json
{
  "mcpServers": {
    "filingpulse": {
      "url": "https://filingpulse.neuramance.com/mcp"
    }
  }
}
```

### Pro Tier Authentication (`300 req/min`)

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

### Verify via `curl`

```sh
curl -s https://filingpulse.neuramance.com/v1/signals/summary | jq .

curl -s https://filingpulse.neuramance.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | jq .

curl -s https://filingpulse.neuramance.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_calibrated_intel_signals","arguments":{"symbol":"NVDA","limit":3}}}' | jq .
```

## MCP Tools (v0.3.0 — 5 Live Tools)

| Tool | Parameters | Description |
|---|---|---|
| `lookup_sec_8k` | `symbol: string`, `limit?: integer (1-20)` | Live on-demand SEC EDGAR lookup for any US ticker returning the latest 8-K, 10-Q, and 10-K filings with item codes, dates, accession numbers, and exact SEC EDGAR URLs. |
| `lookup_finra_short_volume` | `symbol: string`, `days?: integer (1-20)` | Live on-demand FINRA Reg SHO CNMS daily short volume lookup for any US equity or ETF returning daily short volume, exempt volume, total volume, and `short_ratio`. |
| `get_calibrated_intel_signals` | `symbol?: string`, `limit?: integer (1-100)` | Read Brier-calibrated, anti-chase gated US public-domain swing signals. |
| `get_brier_leaderboard` | none | Read live forward Brier score, hit rate, payoff ratio, and Rank IC per signal source. |
| `get_cybernetics_state` | none | Read live `PaperOnly` arena scoreboard, walk-forward DSR, and CPCV/PBO health telemetry. |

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
| **Free** | `15 req/min` | None required | `$0/mo` |
| **Pro** | `300 req/min` | `Authorization: Bearer fp_live_...` | [`$49/mo` via Stripe](https://buy.stripe.com/3cIbJ020P2Zf7io4KAeUU00) |

Pro API keys are provisioned automatically upon checkout completion and revoked automatically on subscription cancellation.

## Data Honesty & Disclaimer

- **Public-domain sources only:** SEC EDGAR 8-K, FINRA Reg SHO daily short volume, FRED macro series, and CFTC COT positioning. Zero OPRA or licensed exchange feed redistribution.
- **Strict `PaperOnly` telemetry:** Informational research analytics only, not investment advice. Historical and paper performance do not guarantee future returns.
