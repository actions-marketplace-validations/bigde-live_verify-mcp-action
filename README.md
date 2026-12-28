# AgentTrustLabs â€” MCP Security & Schema Pinning Gate (`verify-mcp-action`)

[![AgentTrustLabs](https://agenttrustlabs.com/badge/agenttrustlabs-com-mcp.svg)](https://agenttrustlabs.com)

Drop-in GitHub Action to audit any remote **Model Context Protocol (MCP)** server in CI/CD against:
- **Static Tool Poisoning & Prompt Override Injection** (including zero-width Unicode steganography)
- **Transport, HSTS, OAuth 2.1 (`RFC 9728`) & EU AI Act Art. 12/50 Readiness**
- **Silent Schema Drift ("Rug Pulls" / CVE-2025-53967 class supply-chain mutations)** via deterministic **RFC 8785 + SHA-256** manifest pinning *(Team & CI Gate)*
- Native **SARIF v2.1.0** export directly into **GitHub Security â†’ Code Scanning** *(Team & CI Gate)*

## Quickstart (12 Lines)

```yaml
name: MCP Security Gate
on:
  pull_request:
  schedule:
    - cron: '15 6 * * *'

permissions:
  contents: read
  security-events: write

jobs:
  verify-mcp:
    runs-on: ubuntu-latest
    steps:
      - name: Audit MCP Server
        id: mcp_gate
        uses: bigde-live/verify-mcp-action@v1
        with:
          target_url: 'https://mcp.yourdomain.com/mcp'
          min_score: '70'
          fail_on_poisoning: 'true'
          # Optional: Team & CI Gate (199 EUR/mo) unlocks SARIF v2.1.0 & fail_on_drift
          api_key: ${{ secrets.ATL_API_KEY }}

      - name: Upload SARIF v2.1.0 to GitHub Code Scanning (Team Plan)
        if: always() && steps.mcp_gate.outputs.sarif_file != ''
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: ${{ steps.mcp_gate.outputs.sarif_file }}
```

## Free vs Paid Capabilities

| Feature | Free (`0 â‚¬`, no key) | Builder (`39 â‚¬/mo`) | Team & CI Gate (`199 â‚¬/mo`) |
| --- | --- | --- | --- |
| CI Trust Score & Tool-Poisoning Check (JSON) | Yes (`15 req/hr` shared runner IP) | Uncapped CI JSON checks | Uncapped CI checks |
| Public Trust Grade Ceiling | Capped at **Grade B (`84/100`)** | **Verified Grade A+** Badge (`1` MCP) | **Verified Grade A+** Badge (`5` MCPs) |
| Signed Compliance Dossier (`.md` / `.json`) & RFC 3161 Black-Box | No | Yes (`10,000` events/mo) | Yes (`250,000` events/mo) |
| GitHub Code Scanning **SARIF v2.1.0** Export | No (`HTTP 402`) | No (`HTTP 402`) | **Yes** |
| Cryptographic `fail_on_drift` / `expected_schema_hash` Gate | No (`HTTP 402`) | No (`HTTP 402`) | **Yes** |
| **24/7 Hourly Background Rug-Pull Monitoring** + Slack & Gemini AI Alerts | No | 24h SLA | **1h SLA + Instant Slack/Webhook + Gemini Forensics** |

Verify domain ownership free at [https://agenttrustlabs.com/claim](https://agenttrustlabs.com/claim) and upgrade at [https://agenttrustlabs.com/pricing](https://agenttrustlabs.com/pricing).

## Inputs & Outputs

- **Inputs:** `target_url` (required), `min_score` (`70`), `fail_on_poisoning` (`true`), `fail_on_drift` (`false`), `expected_schema_hash` (`''`), `api_key` (`''`), `emit_sarif` (`auto`), `sarif_file` (`agenttrustlabs.sarif.json`), `api_origin` (`https://agenttrustlabs.com`).
- **Outputs:** `grade`, `score`, `schema_hash`, `verify_url`, `sarif_file` (populated only when SARIF v2.1.0 is generated).
