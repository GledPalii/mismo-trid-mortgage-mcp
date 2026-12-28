# Privacy Policy — US Mortgage MISMO 3.4 XML & CFPB TRID Compliance MCP Server

**Effective Date:** December 28, 2026  
**Operator:** BAU MCP (`https://apify.com/bau-mcp`)  
**Service:** `bau-mcp/mismo-trid-mortgage-mcp` (`io.github.GledPalii/mismo-trid-mortgage-mcp`)  
**Contact:** `gledpalii@gmail.com`

---

## 1. Stateless Processing & Zero Retention of Borrower Data

The **US Mortgage MISMO 3.4 XML & CFPB TRID Compliance MCP Server** is designed as a **strictly stateless deterministic computation engine**:

- **No Persistent Storage in Standby MCP Mode:** When invoked over Streamable HTTP (`/mcp`) in Apify Standby mode, all MISMO XML payloads, borrower attributes, income/liability figures, and Loan Estimate / Closing Disclosure fee inputs are processed strictly in ephemeral container memory (`RAM`) solely for the duration of the single HTTP request and are immediately discarded once the JSON-RPC response is returned.
- **No Third-Party AI / External Data Sharing:** All XML parsing, ULAD validation, PITI/DTI/LTV amortization, TRID tolerance bucketing, and 2026 Qualified Mortgage calculations execute 100% offline inside the isolated Apify container using deterministic Python logic. We never transmit loan files, borrower names, Social Security Numbers, or fee schedules to any third-party LLM, external API, analytics broker, or advertising network.
- **Automatic SSN Masking:** When parsing MISMO XML files containing `TaxpayerIdentifierValue` (SSN/ITIN), the server validates the 9-digit structure in memory and returns only the masked format (`***-**-XXXX`) in structured output—never echoing raw 9-digit SSNs back into tool output payloads.
- **Zero External Network Calls (Except Explicit User-Provided `file_url`):** The XML parser runs with external entity resolution and network access disabled (`resolve_entities=False, no_network=True, load_dtd=False`). Outbound HTTP requests occur only if the caller explicitly supplies a public `file_url`, which is strictly filtered against private, loopback, and cloud-metadata IP ranges (SSRF protection).

## 2. Apify Platform Run Storage (Normal Actor Runs & OAuth MCP)

When executed via Apify Console Normal Runs, REST API, or Apify's OAuth 2.1 router (`https://mcp.apify.com/?tools=bau-mcp/mismo-trid-mortgage-mcp`), input and dataset outputs are stored within **your own private Apify account storage** subject to your Apify retention settings and the [Apify Privacy Policy](https://apify.com/privacy-policy). The Operator (`BAU MCP`) does not have access to private run inputs or private dataset items inside customer Apify accounts.

> **Production PII Best Practice:** For maximum GLBA / data-minimization hygiene in production loan origination pipelines, we recommend masking or omitting raw borrower SSNs before passing MISMO XML files to any cloud endpoint, or passing structured fee/loan JSON inputs when running `calculate_dti_ltv_piti`, `audit_trid_le_vs_cd`, or `check_qm_points_and_fees`.

## 3. Billing & Telemetry

Only anonymized Pay-Per-Event billing event counts (e.g., `mismo-parse`, `trid-le-vs-cd-audit`) are recorded by Apify's platform billing system to process usage charges. No loan contents or borrower PII are included in billing events.

## 4. Contact & Data Inquiries

For security disclosures, compliance questionnaires, or privacy questions, contact: **gledpalii@gmail.com**.
