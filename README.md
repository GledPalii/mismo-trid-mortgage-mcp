# US Mortgage MISMO 3.4 XML & CFPB TRID Compliance MCP Server

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=US%20Mortgage%20MISMO%20%26%20TRID%20MCP&connectorUrl=https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dbau-mcp%2Fmismo-trid-mortgage-mcp)

**The deterministic Model Context Protocol (MCP) server engineered for US residential mortgage origination, underwriting automation, and CFPB regulatory compliance.**

Give **Claude, ChatGPT, Cursor, Windsurf, VS Code, n8n, LangChain, CrewAI**, or custom FinTech / LOS AI agents **zero-hallucination, exact `Decimal` (`ROUND_HALF_UP`)** tools to parse **MISMO 3.4 / 3.6 XML (ULAD / Fannie Mae DU / Freddie Mac LPA)** loan files, run **14-point AUS pre-submission audits**, calculate **monthly P&I, PITI/PITIA, Front-End & Back-End DTI, LTV/CLTV** against **Conventional, FHA, and VA** guidelines (including **2026 FHFA conforming loan limits**), compare **Loan Estimate (LE) vs Closing Disclosure (CD)** under **CFPB TRID (12 CFR § 1026.19(e)(3))** with exact mandatory **Borrower Tolerance Cure Amount (USD)**, and verify **2026 Qualified Mortgage (QM) Points & Fees & APR-APOR Spreads (12 CFR § 1026.43)**.

> **Try immediately with zero setup:** Click **Start** in Apify Console with the prefilled `demo_self_test` action to run a free US residential mortgage benchmark (clean vs defective MISMO 3.4 ULAD audit, PITI/DTI/LTV underwriting, TRID LE vs CD cure calculation, and 2026 QM test) in 3 seconds.

---

## Why Deterministic Mortgage Math Matters

General-purpose LLMs routinely hallucinate mortgage amortization formulas, misclassify TRID Section C vs Section E transfer taxes vs recording fees, confuse 0% Zero Tolerance with 10% Cumulative Tolerance buckets, or apply outdated pre-2026 CFPB Qualified Mortgage Points & Fees tiers. This server eliminates compliance drift using pure deterministic Python `Decimal` arithmetic (`ROUND_HALF_UP`), XXE-hardened `lxml` XML parsing, and codified Regulation Z federal rules.

---

## Included MCP Tools & Pay-Per-Event Pricing

Apify's Free plan includes **$5/month free credit** (up to **250 free MISMO XML parses**, **125 ULAD DU/LPA audits**, or **60 full CFPB TRID LE vs CD tolerance cure audits** per month).

| MCP Tool / Action | Event Name | Price (USD) | What It Does |
|---|---|---:|---|
| `parse_mismo_loan` | `mismo-parse` | $0.02 | Parse MISMO 3.4 / 3.6 XML (ULAD / Fannie Mae DU / Freddie Mac LPA / LE / CD): borrowers, masked SSNs, credit scores, qualifying incomes, liabilities, assets, subject property, loan terms, closing fees, and exact P&I/LTV preview. |
| `audit_mismo_ulad_compliance` | `mismo-audit` | $0.04 | 14-point deterministic DU / LPA pre-submission QA audit (MISMO version, duplicate `xlink:label`, dangling `RELATIONSHIP` arcs, SSN/DOB/income/property completeness, LTV cap, fee & P&I math reconciliation, APR sanity, TRID 3-day CD timing). Returns `PASS`/`WARN`/`FAIL` + `0-100` score. |
| `calculate_dti_ltv_piti` | `mismo-dti-ltv-piti` | $0.02 | Exact `Decimal` annuity monthly P&I, PITI/PITIA (taxes, insurance, PMI/MIP, HOA), Front-End & Back-End DTI, LTV/CLTV, 2026 FHFA conforming loan limits ($832,750 1-unit baseline / $1,249,125 high-cost), and Conventional (Fannie/Freddie), FHA, and VA eligibility evaluation. |
| `audit_trid_le_vs_cd` | `trid-le-vs-cd-audit` | $0.08 | Full federal **CFPB TRID (12 CFR § 1026.19(e)(3))** Loan Estimate vs Closing Disclosure reconciliation: classifies every closing fee into **0% Zero Tolerance**, **10% Cumulative Tolerance**, or **Unlimited**, catches lender credit reductions and 3-business-day CD timing alerts, and outputs the exact mandatory **Borrower Tolerance Cure Amount (USD)** + Markdown executive report. |
| `check_qm_points_and_fees` | `qm-points-fees-check` | $0.04 | Official **2026** (plus 2025 & 2024) **CFPB Qualified Mortgage (QM) Points & Fees Test (12 CFR § 1026.43(e)(3))** with 3% / $4,139 / 5% / $1,380 / 8% CPI-adjusted tiers, bona fide discount point exclusions, Total Loan Amount adjustment, exact QM cure amount, and **General QM APR-APOR Spread** (`Safe Harbor QM` vs `Rebuttable Presumption QM` vs `Non-QM`). |
| `lookup_mismo_field` | `mismo-lookup` | $0.005 | Instant offline lookup of official MISMO 3.4 XPath fields, ULAD requirements, allowed enumerations, and CFPB TRID tolerance buckets by element name or keyword. |
| `export_underwriting_csv` | `mismo-export-csv` | $0.02 | Export a parsed MISMO 3.4 underwriting & fee summary OR a complete TRID LE vs CD Tolerance Cure Schedule into clean Excel-ready US CSV (`UTF-8 BOM`, comma delimiter). |

### Bonus Built-in MCP Resources & Prompts (Free)
- **Resources:** `mismo://trid/tolerance-rules` (CFPB 12 CFR § 1026.19(e)(3) bucket rules & cure formulas), `mismo://qm/thresholds-2026` (2026/2025 CFPB QM Points & Fees + APR-APOR spreads + 2026 FHFA Conforming Loan Limits)
- **Prompts:** `underwriting_pre_submission_review` (end-to-end DU/LPA + DTI/LTV + QM workflow), `trid_closing_disclosure_cure_memo` (TRID LE vs CD cure memo workflow)

---

## Quick Connect (2 Ways to Connect Any AI Client)

### Option 1 — 1-Click OAuth 2.1 (Claude.ai, ChatGPT Connectors, Cursor, VS Code)

No manual API token required — authenticate directly via OAuth 2.1:

```text
https://mcp.apify.com/?tools=bau-mcp/mismo-trid-mortgage-mcp
```

### Option 2 — Direct Native 7-Tool Standby MCP Endpoint (Bearer Token)

Connect directly to all 7 individual FastMCP tools over Streamable HTTP:

```json
{
  "mcpServers": {
    "mismo-trid-mortgage": {
      "url": "https://bau-mcp--mismo-trid-mortgage-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Python (`fastmcp` Client)

```python
import asyncio
from fastmcp import Client
from fastmcp.client.transports import StreamableHttpTransport

async def main():
    transport = StreamableHttpTransport(
        url="https://bau-mcp--mismo-trid-mortgage-mcp.apify.actor/mcp",
        headers={"Authorization": "Bearer <YOUR_APIFY_TOKEN>"},
    )
    async with Client(transport) as client:
        res = await client.call_tool("lookup_mismo_field", {"query": "TransferTaxTotal"})
        print(res.content[0].text)

asyncio.run(main())
```

---

## Example Output: CFPB TRID Tolerance Cure Audit (`audit_trid_le_vs_cd`)

| Tolerance Bucket | CFR Citation | LE Baseline | Max Allowed CD | Actual CD | Variance | Cure Required |
|---|---|---:|---:|---:|---:|---:|
| `ZERO_TOLERANCE` | 12 CFR § 1026.19(e)(3)(i) | $4,805.00 | $4,805.00 | $5,405.00 | +$600.00 | **$600.00** |
| `TEN_PERCENT_CUMULATIVE` | 12 CFR § 1026.19(e)(3)(ii) | $2,000.00 | $2,200.00 | $2,380.00 | +$380.00 | **$180.00** |
| `UNLIMITED` | 12 CFR § 1026.19(e)(3)(iii) | $2,700.00 | Unlimited | $3,495.00 | +$795.00 | **$0.00** |
| **Lender Credit Reduction** | 12 CFR § 1026.19(e)(3)(i) | $1,000.00 | $1,000.00 | $750.00 | -$250.00 | **$250.00** |

> **Total Mandatory Borrower Tolerance Cure:** **`$1,030.00`** (`FAIL_CURE_REQUIRED`) — Lender must issue a $1,030.00 Tolerance Cure Credit on the Closing Disclosure or refund the borrower within 60 calendar days of consummation per 12 CFR § 1026.19(f)(2)(v).

---

## Security & Standards Compliance

- **Zero XXE Vulnerability:** `lxml.etree.XMLParser(resolve_entities=False, no_network=True, huge_tree=False, load_dtd=False)`.
- **Strict SSRF Protection:** All `file_url` parameters block loopback, private RFC1918, link-local (`169.254.169.254`), `.local`/`.internal`, and non-HTTP(S) schemes before any network call.
- **Exact Accounting Precision:** Every currency amount, annuity P&I payment, DTI/LTV ratio, TRID cure, and QM cap uses Python `Decimal` with `ROUND_HALF_UP`.
- **Zero External API Dependencies:** 100% deterministic offline rules and 2026 CFPB / FHFA federal threshold tables — no paid third-party API keys required.
- **Stateless Horizontal Scaling:** Configured with `stateless_http=True` for Apify Standby Mode.
- **Privacy & Zero Retention:** Stateless RAM-only processing with automatic SSN masking (`***-**-XXXX`) — see [PRIVACY.md](https://github.com/GledPalii/mismo-trid-mortgage-mcp/blob/main/PRIVACY.md).
- **n8n Automation Template:** Import the ready-to-run TRID Tolerance Cure alert workflow directly from [examples/n8n-trid-cure-workflow.json](https://github.com/GledPalii/mismo-trid-mortgage-mcp/blob/main/examples/n8n-trid-cure-workflow.json).
- **Official Registry & Directories:** Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=mismo-trid-mortgage-mcp), [Glama MCP Connectors](https://glama.ai/mcp/connectors/io.github.GledPalii/mismo-trid-mortgage-mcp), and [mcpservers.org](https://mcpservers.org/servers/gledpalii/mismo-trid-mortgage-mcp).

## More AI-First Commercial MCP Servers by BAU MCP

- **App Store & Google Play Reviews & Intelligence MCP:** [apify.com/bau-mcp/app-store-google-play-mcp](https://apify.com/bau-mcp/app-store-google-play-mcp) — Unified iOS & Android reviews, 8-category 1–3★ pain points, version regression alerts, and competitor matrices.
- **GAEB DA XML & DIN 276:2018-12 Construction Tender MCP:** [apify.com/bau-mcp/gaeb-din276-mcp-server](https://apify.com/bau-mcp/gaeb-din276-mcp-server) — VOB/A BoQ auditing, multi-bidder Preisspiegel anomaly detection, `.x84` bid generation, and DIN 276 classification.

## Registry & Directory Links

[![M8ven Score](https://m8ven.ai/badge/mcp/gledpalii-mismo-trid-mortgage-mcp-h4wjn4?v=132ac745678fd767c0c586aa6c186c2f)](https://m8ven.ai/mcp/gledpalii-mismo-trid-mortgage-mcp-h4wjn4?s=readme)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gledpalii-mismo-trid-mortgage-mcp-a340b628/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gledpalii-mismo-trid-mortgage-mcp-a340b628)


*Keywords: MISMO 3.4 XML, MISMO 3.6, ULAD, Fannie Mae DU, Freddie Mac LPA, CFPB TRID, 12 CFR 1026.19, Loan Estimate, Closing Disclosure, Tolerance Cure Calculator, 0% Zero Tolerance, 10% Cumulative Tolerance, Qualified Mortgage, QM Points and Fees, 12 CFR 1026.43, APOR Spread, Safe Harbor QM, PITI Calculator, DTI Calculator, LTV CLTV, FHFA 2026 Conforming Loan Limits, US Mortgage Compliance MCP Server, FinTech AI Agent.*
