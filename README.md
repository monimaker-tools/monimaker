# Monimaker

Pay-per-call tools for AI agents. No signup, no API key. 57 tools over MCP and HTTP, paid in USDC with [x402](https://www.x402.org/) on Base (also Polygon, Arbitrum and Solana).

- **Site:** https://monimaker-tools.netlify.app
- **MCP (streamable HTTP):** `https://monimaker-tools.netlify.app/api/agent/mcp`
- **Official MCP Registry:** [`app.netlify.monimaker-tools/monimaker`](https://registry.modelcontextprotocol.io/v0/servers?search=app.netlify.monimaker-tools/monimaker) (v0.13.0)
- **OpenAPI:** https://monimaker-tools.netlify.app/agent/openapi.json
- **Agent docs (llms.txt):** https://monimaker-tools.netlify.app/agent/llms.txt
- **Integrations:** [INTEGRATIONS.md](./INTEGRATIONS.md) or https://monimaker-tools.netlify.app/agent/integrations.md
- **MCP server card:** [server.json](./server.json)

This repository is **documentation only**. It does not contain server code, secrets, or API keys.

## Try it in Glama

You can browse the tools, see the quality score, and test the server online with [MCP Inspector](https://glama.ai/mcp/inspector):

[![Monimaker MCP connector](https://glama.ai/mcp/connectors/app.netlify.monimaker-tools/monimaker/badges/score.svg)](https://glama.ai/mcp/connectors/app.netlify.monimaker-tools/monimaker)

## Install (one-liners)

**Claude Code**

```bash
claude mcp add --transport http monimaker https://monimaker-tools.netlify.app/api/agent/mcp
```

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "monimaker": { "url": "https://monimaker-tools.netlify.app/api/agent/mcp" }
  }
}
```

**Free trial over HTTP** (tools priced at or below $0.0033)

```bash
curl -H "X-Free-Trial: 1" "https://monimaker-tools.netlify.app/api/agent/crypto-price?symbols=BTC,ETH"
```

More copy-paste snippets (Claude Desktop, VS Code, LangChain, CrewAI, Coinbase AgentKit, OpenAI Responses): [INTEGRATIONS.md](./INTEGRATIONS.md).

## Free trial

Tools priced at **$0.0033 USDC or less** answer **3 free calls per day per caller IP** (UTC day). That is 36 of the 57 tools.

- **MCP `tools/call`:** automatic when no payment is sent. The result includes a `freeTrial` object.
- **HTTP:** send header `X-Free-Trial: 1` (or `free_trial=1` in the query or body). Without it you get the normal x402 `402`.
- After the daily limit, or for tools above $0.0033, you get HTTP 402 with an x402 v2 `PAYMENT-REQUIRED` header. Pay with an x402 client and retry.
- `tools/list` and invalid input (`400`) are always free. Live-data tools are charged only when they answer.

## Pricing

Prices are USDC per successful call. Networks: Base (`eip155:8453`) first, also Polygon, Arbitrum One and Solana. The 402 response is authoritative.

Trial column: yes = included in the 3 free calls/day.

### Crypto and markets

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `crypto_price` | $0.001 | yes | Spot prices (Chainlink + Hyperliquid) |
| `treasury_yields` | $0.001 | yes | U.S. Treasury yields |
| `funding_rates` | $0.002 | yes | Perp funding rates (Hyperliquid) |
| `perp_basis_oi` | $0.002 | yes | Perp basis and open interest |
| `stablecoin_peg` | $0.002 | yes | Stablecoin peg checks |

### Weather

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `weather_forecast` | $0.002 | yes | Forecast (NOAA NWS in the U.S., MET Norway elsewhere) |
| `weather_history` | $0.003 | yes | Daily history (NOAA GHCN-Daily) |

### Digital twins and site data

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `elevation_point` | $0.002 | yes | Ground elevation at a point |
| `elevation_grid` | $0.004 | no | Elevation grid |
| `flood_zone` | $0.004 | no | FEMA flood zone (not an official determination) |
| `buildings_bbox` | $0.005 | no | OSM building footprints with resolved heights |
| `solar_pvwatts` | $0.005 | no | NREL PVWatts solar estimate |
| `buildings_gltf` | $0.015 | no | Extruded glTF 2.0 of area buildings |
| `site_context` | $0.02 | no | Combined site screening pack |

### Health, science and SEC

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `clinical_trials` | $0.004 | no | ClinicalTrials.gov search |
| `drug_safety` | $0.004 | no | openFDA labels, events, recalls |
| `pubmed_search` | $0.004 | no | PubMed citations |
| `insider_trades` | $0.005 | no | SEC insider trades |
| `fund_holdings` | $0.005 | no | SEC 13F holdings |

### U.S. law and regulation

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `prompt_guard` | $0.003 | yes | Prompt-injection / jailbreak screen |
| `extract_tables` | $0.003 | yes | Tables from a web page to JSON/CSV/XLSX |
| `federal_register` | $0.003 | yes | Federal Register search |
| `congress_bills` | $0.003 | yes | Congress.gov bill list |
| `congress_bill` | $0.003 | yes | Congress.gov bill detail |
| `regulations_search` | $0.003 | yes | Regulations.gov search |
| `comment_periods` | $0.003 | yes | Open comment periods |
| `extract_tables_pdf` | $0.01 | no | Tables from a PDF |
| `regulatory_changes` | $0.01 | no | Regulatory changes digest |

### Hacker News

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `hn_front_page` | $0.002 | yes | Current front page |
| `hn_thread` | $0.003 | yes | Thread read |
| `hn_search` | $0.005 | no | Algolia HN search |

### Everyday data tools (all on the free trial)

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `pii_redact` | $0.002 | yes | Redact PII and secrets |
| `read_url` | $0.0033 | yes | Page as clean Markdown |
| `package_health` | $0.0033 | yes | Dependency health |
| `company_check` | $0.0033 | yes | Company registry check |
| `fx_rate` | $0.0033 | yes | FX rates |
| `business_calendar` | $0.0033 | yes | Business holidays |
| `sanctions_screen` | $0.0033 | yes | Sanctions screen |
| `email_check` | $0.0033 | yes | Email check |
| `domain_check` | $0.0033 | yes | Domain check |
| `pet_travel_rules` | $0.0033 | yes | Pet travel rules |
| `pet_food_safety` | $0.0033 | yes | Pet food safety |
| `phone_parse` | $0.0033 | yes | Phone parse |
| `timezone_convert` | $0.0033 | yes | Timezone convert |
| `us_zip_lookup` | $0.0033 | yes | U.S. ZIP lookup |
| `special_date` | $0.0033 | yes | Special dates |
| `zodiac_lookup` | $0.0033 | yes | Sun sign and Chinese zodiac (entertainment) |
| `name_stats` | $0.0033 | yes | Name statistics |
| `food_nutrition` | $0.0033 | yes | Food nutrition |
| `plant_hardiness` | $0.0033 | yes | USDA plant hardiness |

### Official calculators and source grounding

| Tool | Price | Trial | What it does |
| --- | ---: | --- | --- |
| `check_url` | $0.01 | no | URL exists, title, archive snapshot |
| `extract_metadata` | $0.01 | no | OpenGraph / JSON-LD metadata |
| `cfe_calculate` | $0.01 | no | Mexico CFE / DAC bill estimate |
| `india_customs` | $0.01 | no | India customs / baggage duty |
| `eu261_check` | $0.01 | no | EU261 / UK261 flight compensation |
| `nomina_mx` | $0.01 | no | Mexico payroll (ISR, IMSS) |
| `cfdi_parse` | $0.01 | no | Parse a CFDI (SAT invoice) XML |

57 tools total.

## License

The documentation in this repository is [MIT](./LICENSE). The live tools and site are a hosted service, not open-sourced here.
