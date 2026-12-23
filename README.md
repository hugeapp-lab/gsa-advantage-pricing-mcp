# GSA Advantage! Pricing, CALC+ Labor Rates & Federal Award MCP

The all-in-one, browserless **GovCon Procurement Intelligence Apify Actor + Streamable HTTP MCP Server** (`gsa-advantage-pricing-mcp`).

Built on pure Node 22 `fetch` (512 MB RAM, sub-second responses, zero Puppeteer breakage), this server fuses **three live federal procurement systems** into a single MCP endpoint for capture managers, federal IT VARs, proposal teams, and procurement AI agents:

1. **GSA Advantage!** — Live catalog pricing, competing MAS Schedule quotes, SIN/Contract/Part #/Set-Aside search, and per-contract price-change alerts.
2. **GSA CALC+ v3** — Keyless official MAS hourly labor ceiling rates with **true full-population market percentiles** (`P10`, `P25`, `P50`, `Avg`, `P75`, `P90`) and YoY escalation modeling.
3. **USASpending.gov v2** — Keyless official federal contract obligations, parent GSA Schedule IDV rollups (contract ceilings, delivery order counts, total dollars won), SAM.gov UEIs, and top buying agencies (DoD, VA, HHS, DHS).
4. **Deterministic Federal Compliance Shield** — Automated **FAR 25.003 TAA compliance**, **Buy American Act (BAA)** threshold guidance, **NDAA Section 889** prohibited-entity screening (Huawei, ZTE, Hytera, Hikvision, Dahua), **AbilityOne (FAR 8.7)** mandatory-source alerts, and contract expiration/suspension checks.

---

## 6 MCP Tools (Standby Mode — `POST /mcp`)

Every tool supports `compact: true` for ultra-lean, token-efficient LLM agent responses (~65% fewer tokens).

| Tool | Event Price | What It Solves |
| --- | :---: | --- |
| `search_gsa_advantage` | `$0.02` | Search live GSA Advantage! by **keyword**, **exact part number**, **manufacturer**, **GSA contract number**, **SIN**, **socioeconomic set-aside** (`small_business`, `8a`, `wosb`, `sdvosb`, `hubzone`, `sdb`), **Made in USA**, or **special program** (`SCRIPTS`). |
| `get_gsa_product_details` | `$0.02` | Inspect any GSIN for full specs, SIN/Schedule, **Federal Compliance Shield** (`TAA`, `BAA`, `NDAA 889`, `AbilityOne`, contract health), and **all competing Schedule vendor offers** sorted by lowest unit price. |
| `benchmark_gsa_labor_rates` | `$0.02` | Query live **GSA CALC+ v3** for **full-population market percentiles** (`P10`–`P90`, `Avg`, `StdDev`), annual escalation %, market breakdown (business size, worksite, security clearance, education), and matching MAS contracts. |
| `get_federal_award_history` | `$0.02` | Query live **USASpending.gov v2** by GSA contract number, vendor name/UEI, or keyword for parent IDV ceilings, rolled-up delivery order obligations, top buying agencies, and recent awards. |
| `analyze_rfq_bom` | `$0.05` | **One-shot RFQ IGCE & Price-to-Win analyzer.** Price up to 25 hardware/software BOM lines + 15 labor roles with target set-aside (`small_business`, `8a`, `wosb`, `sdvosb`, `hubzone`), compliance flags, and rolled-up aggressive / median / conservative totals. |
| `audit_competitor_contract` | `$0.05` | **3-Way Competitor GSA Schedule Teardown.** Benchmarks a competitor's catalog SKUs against competing GSA offers (price win rate, % vs lowest/median, pricing posture) AND enriches with USASpending.gov contract ceiling, actual federal dollars won, and top buying agencies. |

---

## Connect Any MCP Client in 30 Seconds (Claude Desktop, Cursor, n8n, OpenAI Agents)

```json
{
  "mcpServers": {
    "gsa-advantage-pricing": {
      "url": "https://docket--gsa-advantage-pricing-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Real Live Output Example — `analyze_rfq_bom` (2 Cisco BOM Lines + 1 FTE Senior Cloud Engineer)

```json
{
  "summary": {
    "totalProductLines": 2,
    "matchedProductLines": 2,
    "totalLaborLines": 1,
    "matchedLaborLines": 1,
    "productTotals": { "lowest": 76629.33, "median": 94255.73 },
    "laborTotals": { "p25": 334118.4, "median": 367948.8, "p75": 410745.6 },
    "grandTotalIgce": {
      "aggressive": 410747.73,
      "competitiveMedian": 462204.53,
      "conservative": 522627.73
    },
    "nonTaaLineCount": 0,
    "ndaa889FlaggedLineCount": 0
  }
}
```

### Real Live Output Example — `audit_competitor_contract` (`GS-35F-303DA`)

```json
{
  "contractNumber": "GS-35F-303DA",
  "contractorProfile": {
    "vendorName": "PROMARK TECHNOLOGY INC",
    "vendorId": "JUP5NWBUV9D6",
    "contractStartDate": "2016-05-04",
    "contractEndDate": "2031-05-03"
  },
  "auditSummary": {
    "totalCatalogItems": 752337,
    "avgPremiumOverLowestPercent": 3.94,
    "avgDeltaVsMedianPercent": -0.93,
    "pricingPosture": "competitive"
  },
  "federalAwardContext": {
    "contractCeiling": 217000000,
    "totalDeliveryOrders": 527,
    "totalFederalObligations": 32099668.67,
    "topBuyingAgencies": [
      { "agencyName": "Department of Defense", "agencyCode": "DOD", "obligatedAmount": 6767497.6 }
    ]
  }
}
```

---

## Automated Weekly Price-Change Monitoring (Slack / Teams / Discord / Webhook)

Put this Actor on a weekly **Apify Schedule** with `onlyChanges: true`, `includeVendorDetails: true`, and your `webhookUrl` (auto-formatted for **Slack, Microsoft Teams, Discord, or generic JSON**):
- Tracks per-GSIN **rolling 12-run price history** (`historicalLow`, `historicalHigh`, `historicalTrendPercent`) in Apify's Key-Value Store (`gsa-advantage-state`).
- Detects `new_item`, `price_dropped`, `price_increased`, `new_competitor_contract`, `competitor_exited`, `competitor_price_dropped`, `sale_started`, and delisted `removedItems[]`.
- Pushes an instant digest to Slack/Teams whenever competitors move prices or enter your SIN.

### Batch Modes
1. `gsa_advantage_products` *(default: `query: "Cisco"`, `maxResults: 25`)*
2. `gsa_product_detail` *(accepts `gsins[]`)*
3. `gsa_calc_labor_rates` *(full-population CALC+ percentiles + rows)*
4. `rfq_bom_analysis` *(batch IGCE + compliance report)*
5. `competitor_contract_audit` *(GSA catalog benchmark + USASpending obligations)*
6. `federal_award_history` *(USASpending.gov contract/vendor awards & agencies)*

---

## Pay-Per-Event Pricing (`.actor/pay_per_event.json`)

| Event | Price (USD) | Description |
| --- | :---: | --- |
| `mcp-tool-call` | `$0.02` | Standard MCP tool (`search_gsa_advantage`, `get_gsa_product_details`, `benchmark_gsa_labor_rates`, `get_federal_award_history`) |
| `mcp-workflow-call` | `$0.05` | Multi-source MCP workflow (`analyze_rfq_bom`, `audit_competitor_contract`) |
| `product-result` | `$0.005` | GSA Advantage! product or USASpending award record in batch mode |
| `product-detail-lookup` | `$0.01` | Product detail, compliance shield & competing vendor offers lookup |
| `labor-rate-result` | `$0.005` | GSA CALC+ v3 labor ceiling rate record in batch mode |

---

## Common GovCon & Federal Procurement Use Cases

### 1. GSA Advantage! Pricing & Catalog API (No Browser Scraping Required)
Query live **GSA Advantage!** products programmatically by **manufacturer part number**, **keyword**, **GSA Schedule contract number** (`GS-35F-...`, `47QTCA...`), **Special Item Number (SIN)**, or **socioeconomic set-aside** (`Small Business`, `8(a)`, `WOSB`, `SDVOSB`, `HUBZone`, `SDB`). Compare every competing MAS vendor offer sorted by lowest unit price, delivery lead time, FOB terms, and active promotional sales.

### 2. GSA CALC+ v3 Labor Rate Benchmark API
Build defensible federal labor proposals and Independent Government Cost Estimates (**IGCEs**) using live **GSA CALC+ v3** hourly ceiling rates. Unlike simple scrapers that average only the cheapest rows, this Actor extracts **true full-population market percentiles** (`P10`, `P25`, `P50/median`, `Avg`, `P75`, `P90`, `StdDev`), YoY escalation %, and breakdowns by business size, worksite, security clearance, and education level.

### 3. Automated FAR 25.003 TAA, Buy American Act & NDAA Section 889 Compliance Screening
Eliminate federal compliance disqualifications before submitting an RFQ quote. Every product detail and BOM line automatically evaluates:
- **FAR 25.003 Trade Agreements Act (TAA)** designated country of origin status
- **Buy American Act (BAA)** vs. WTO GPA `$174K` threshold applicability
- **NDAA Section 889 (FAR 52.204-25)** prohibited entity screening (Huawei/HiSilicon, ZTE, Hytera, Hikvision/Ezviz, Dahua)
- **AbilityOne (FAR Subpart 8.7)** mandatory source alerts and GSA contract expiration/suspension risk

### 4. Competitor GSA Schedule Audits & USASpending.gov Revenue Verification
Combine **catalog ceiling prices** (GSA Advantage!) with **actual federal contract obligations** (USASpending.gov v2). Enter any competitor's GSA contract number to inspect their SKU price rank vs. market lowest/median, contract ceiling, total delivery orders, SAM.gov UEI, and top buying agencies (DoD, VA, HHS, DHS, GSA).

---

## Frequently Asked Questions (FAQ)

**Does this Actor require a GSA Advantage! login, CALC+ API key, or USASpending API key?**
No. All three official U.S. federal data sources are accessed directly via pure HTTP with automatic GSA session bootstrapping — zero API keys, zero proxies, and zero headless browser overhead.

**Can I connect this to Claude Desktop, Cursor, ChatGPT, or n8n?**
Yes. It runs as a **multi-tenant Streamable HTTP MCP Server** at `https://docket--gsa-advantage-pricing-mcp.apify.actor/mcp` with `compact: true` support on all 6 tools to keep LLM token usage low, and can also be called via the standard Apify REST API or Console batch runs.

**How does weekly competitor price-change monitoring work?**
Enable `onlyChanges: true` (and optionally `includeVendorDetails: true` + `webhookUrl`) on a scheduled run. The Actor tracks rolling 12-run price history and per-contract competing offers in Apify's Key-Value Store and posts instant alerts to **Slack, Microsoft Teams, Discord, or custom webhooks** whenever a competitor drops prices, starts a sale, enters a GSIN, or exits a listing.

**Am I billed if an upstream `.gov` site is temporarily unavailable?**
No. Pay-Per-Event charges are only recorded **after** the upstream GSA Advantage!, CALC+ v3, or USASpending.gov request succeeds.

