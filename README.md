# EU & Global Cross-Border E-Commerce Compliance Open Datasets

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.szboran--consulting-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=boran-compliance-mcp)
[![Glama MCP Server](https://glama.ai/mcp/servers/szboran-consulting/boran-compliance-mcp/badges/score.svg)](https://glama.ai/mcp/servers/szboran-consulting/boran-compliance-mcp)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24939959.svg)](https://doi.org/10.5281/zenodo.24939959)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Structured, machine-readable **JSON & CSV open datasets** maintained by **[Boran Consulting](https://www.szboran.cn/en/tools/)** for cross-border e-commerce sellers, hardware exporters, compliance engineers, and AI agents.

- **Interactive Web Compliance Workbench (12 Tools, No Signup)**: https://www.szboran.cn/en/tools/
- **Live Zero-Auth Remote MCP Server (13 Tools)**: `https://www.szboran.cn/mcp` ([Docs & Playground](https://www.szboran.cn/en/tools/mcp/))
- **Open-Source MCP Stdio Bridge**: https://github.com/szboran-consulting/boran-compliance-mcp

---

## Included Open Datasets (`data/`)

| File | Format | Coverage | Live Interactive Tool |
|---|---|---|---|
| [`data/vat-16-countries.json`](./data/vat-16-countries.json) / [`.csv`](./data/vat-16-countries.csv) | JSON + CSV | 16 VAT / JCT / GST jurisdictions (standard rates, filing cadences, reference timelines) | [Live EU VIES VAT Checker](https://www.szboran.cn/en/tools/vat-check/) · [16-Country VAT Calculator](https://www.szboran.cn/en/tools/vat-calculator/) |
| [`data/epr-25-countries.json`](./data/epr-25-countries.json) / [`.csv`](./data/epr-25-countries.csv) | JSON + CSV | 25 European EPR markets (Germany LUCID/EAR, France ADEME SYDEREP, Packaging/WEEE/Battery) | [Live France ADEME & DE EPR Checker](https://www.szboran.cn/en/tools/epr-check/) · [EU VAT & EPR Matrix](https://www.szboran.cn/en/eu-vat-epr-checker/) |
| [`data/eu-battery-passport-2027.json`](./data/eu-battery-passport-2027.json) | JSON | Regulation (EU) 2023/1542 Art. 77, Feb 18, 2027 scope, DIN DKE SPEC 99100 & Annex XIII 3-tier access | [2027 EU Battery Passport Checker](https://www.szboran.cn/en/battery-passport-checker/) |
| [`data/overseas-companies-13.json`](./data/overseas-companies-13.json) | JSON | 13 overseas company formation jurisdictions (France SAS/SARL, Germany GmbH, UK Ltd, US LLC, HK, PL, etc.) | [Overseas Company Matcher](https://www.szboran.cn/en/overseas-company-matcher/) |

---

## 16-Country Cross-Border VAT / JCT / GST Reference Table

| ISO | Jurisdiction | EU | Standard Rate | Filing Cadence | Reference Timeline | Details |
|---|---|---:|---:|---|---|---|
| `UK` | United Kingdom | No | **20%** | Quarterly (4/yr) | 3-4 weeks (subject to HMRC review) | [Guide](https://www.szboran.cn/en/vat/uk/) |
| `DE` | Germany | Yes | **19%** | Monthly + Annual | 6-8 weeks (subject to German tax office review) | [Guide](https://www.szboran.cn/en/vat/de/) |
| `FR` | France | Yes | **20%** | Monthly | 4-6 weeks (subject to French tax office review) | [Guide](https://www.szboran.cn/en/vat/fr/) |
| `IT` | Italy | Yes | **22%** | Quarterly | 1-2 weeks (subject to Italian tax office review) | [Guide](https://www.szboran.cn/en/vat/it/) |
| `ES` | Spain | Yes | **21%** | Quarterly | 6-10 weeks (subject to Spanish tax office review) | [Guide](https://www.szboran.cn/en/vat/es/) |
| `PL` | Poland | Yes | **23%** | Monthly | 4-6 weeks (subject to Polish tax office review) | [Guide](https://www.szboran.cn/en/vat/pl/) |
| `CZ` | Czechia | Yes | **21%** | Monthly | 4-6 weeks (subject to Czech tax office review) | [Guide](https://www.szboran.cn/en/vat/cz/) |
| `IE` | Ireland | Yes | **23%** | Bi-monthly | 4-6 weeks (subject to Irish Revenue review) | [Guide](https://www.szboran.cn/en/vat/ie/) |
| `AT` | Austria | Yes | **20%** | Monthly / Quarterly | 6-8 weeks (subject to Austrian tax office review) | [Guide](https://www.szboran.cn/en/vat/at/) |
| `NL` | Netherlands | Yes | **21%** | Quarterly | 4-6 weeks (subject to Dutch tax office review) | [Guide](https://www.szboran.cn/en/vat/nl/) |
| `SE` | Sweden | Yes | **25%** | Quarterly | 4-6 weeks (subject to Swedish Tax Agency review) | [Guide](https://www.szboran.cn/en/vat/se/) |
| `AE` | United Arab Emirates | No | **5%** | Quarterly | 3-5 weeks (subject to FTA review) | [Guide](https://www.szboran.cn/en/vat/ae/) |
| `SA` | Saudi Arabia | No | **15%** | Quarterly | 2-4 weeks (subject to ZATCA review) | [Guide](https://www.szboran.cn/en/vat/sa/) |
| `JP` | Japan | No | **10%** | Annual | 4-6 weeks (subject to NTA review) | [Guide](https://www.szboran.cn/en/vat/jp/) |
| `MX` | Mexico | No | **16%** | Monthly | 4-8 weeks (subject to SAT review) | [Guide](https://www.szboran.cn/en/vat/mx/) |
| `AU` | Australia | No | **10%** | Quarterly | 2-4 weeks (subject to ATO review) | [Guide](https://www.szboran.cn/en/vat/au/) |

> **Live Verification Tools**: Verify EU 27 & XI VAT numbers in real time via European Commission VIES at [szboran.cn/en/tools/vat-check](https://www.szboran.cn/en/tools/vat-check/), or batch-check up to 5 EU EOS & UK HMRC EORI numbers at [szboran.cn/en/tools/eori-check](https://www.szboran.cn/en/tools/eori-check/).

---

## Feb 18, 2027 EU Battery Passport Scope Summary (Regulation (EU) 2023/1542)

| Battery Category | Mandatory Battery Passport (Feb 18, 2027)? | Key Technical Standards |
|---|---|---|
| **EV Traction Batteries** | **Yes (Mandatory)** | DIN DKE SPEC 99100 · CEN-CENELEC JTC 24 · ISO/IEC 15459 & 18004 |
| **LMT Batteries (E-Bike / E-Scooter, any Wh)** | **Yes (Mandatory)** | DIN DKE SPEC 99100 · Annex XIII 3-tier QR access |
| **Industrial Batteries > 2 kWh** (Balcony Solar ESS, Home Storage, >2 kWh Power Stations) | **Yes (Mandatory)** | DIN DKE SPEC 99100 · Carbon Footprint + BMS SOH |
| **Portable Batteries (≤ 5 kg) & Industrial ≤ 2 kWh** | No Battery Passport (National Battery EPR & CE still apply) | National Battery EPR (Stiftung EAR / ADEME / etc.) |

---

## Query Live via MCP (Claude Code, Cursor, Antigravity, Windsurf)

```bash
claude mcp add --transport http boran-compliance https://www.szboran.cn/mcp
```

Or add to `mcp.json`:

```json
{
  "mcpServers": {
    "boran-compliance": {
      "url": "https://www.szboran.cn/mcp"
    }
  }
}
```

---

## Disclaimer & License

Informational compliance reference only; does not constitute formal legal, tax, or licensed attorney/CPA advice. All tax rates, registrations, filings, and timelines remain subject to official government and marketplace review.

Licensed under the [MIT License](./LICENSE).
