# Domain Intel MCP & API (v2.0.0)

[![RapidAPI](https://img.shields.io/badge/RapidAPI-Domain%20Intel-0055FF?style=flat-square)](https://rapidapi.com/shikiv-ZkrHCuwAa/api/domain-intel2)
[![Apify](https://img.shields.io/badge/Apify-Actor-97D700?style=flat-square)](https://apify.com/shikitoka/domain-intel-enrichment)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-7C3AED?style=flat-square)](https://mcp-domain.novrana.com/mcp)
[![Live Checker](https://img.shields.io/badge/Live%20Demo-Web%20Checker-10B981?style=flat-square)](https://domain.novrana.com/)

Passive B2B domain intelligence, DNS TXT shadow SaaS unmasking, GEO AI-readiness scoring, security header/DMARC grading, temporal diffing, auto-remediation kits, and head-to-head competitor comparisons. Runs on edge HTTP, HTML (`linkedom`), DNS-over-HTTPS, RDAP, and CT log probes without headless browsers.

Try it in the browser at [domain.novrana.com](https://domain.novrana.com/?domain=stripe.com), or embed a live SVG badge:

```markdown
![AI Readiness](https://domain.novrana.com/badge/stripe.com.svg)
![Security Grade](https://domain.novrana.com/badge/stripe.com.svg?metric=security)
```

## Hosted MCP server (Streamable HTTP + x402 USDC on Base)

Add [`mcp_config.json`](./mcp_config.json) to Claude Desktop, Cursor, Windsurf, or Antigravity:

```json
{
  "mcpServers": {
    "domain-intel": {
      "type": "streamable-http",
      "url": "https://mcp-domain.novrana.com/mcp"
    }
  }
}
```

Discovery calls (`initialize`, `tools/list`, `prompts/list`, `prompts/get`, `ping`) are free and require no API key. Tool executions settle per call over x402 on Base Mainnet (`USDC` `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) or accept an optional `Authorization: Bearer <MCP_API_KEY>` header. Failed tool calls (`isError: true`) are never settled.

### MCP tools and x402 pricing

| Tool | Price (USDC on Base) | Summary |
| --- | --- | --- |
| `analyze_domain` | `$0.005` | Brand metadata, 100+ tech-stack signatures, DNS MX/SPF/DMARC, DNS TXT shadow SaaS, TLS cert, key pages (`/pricing`, `/careers`, `/docs`), `/llms.txt`, `/openapi.json`, AI bot policy, security grade, and `aiReadinessScore`. |
| `xray_domain` | `$0.015` | Runs `analyze_domain` plus Team Cymru BGP/ASN infra unmasking, 10-selector DKIM probing, DNSSEC/CAA/MTA-STS/BIMI checks, IANA RDAP domain age/registrar, `crt.sh` stealth launch subdomains (<30d), and Wayback Machine snapshot velocity. |
| `diff_domain` | `$0.015` | Scans a domain fresh and diffs tech stack, shadow SaaS, `/llms.txt`, `/careers` hiring signal, AI crawler access, and security grade against the previous recorded snapshot. |
| `remediate_domain` | `$0.025` | Generates drop-in remediation files from live probe gaps: `/llms.txt` Markdown, AI-search `robots.txt` patch, Cloudflare/Vercel security headers, strict DMARC TXT record, and Organization JSON-LD. |
| `compare_domains` | `$0.020` + `$0.005`/extra competitor | Benchmarks a target domain against 1-5 competitors across AI-readiness, GEO citation score, security grade, AI crawler policy, public stack, and DNS shadow SaaS. |
| `analyze_domains_batch` | `$0.005` / domain | Enriches 1-50 domains in parallel with bounded concurrency (1-10, default 3). |

### MCP workflow prompts

- `geo-audit` (`domain`): Runs `xray_domain` and `remediate_domain` to audit AI-readiness, GEO citation score, blocked AI search bots (`OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), and copy-paste `/llms.txt` + `robots.txt` fixes.
- `sdr-outreach` (`domain`, optional `competitor`): Uses `xray_domain` (and `compare_domains` when a competitor is given) to draft fact-backed outbound openers from shadow SaaS, security gaps, and recent CT subdomains.
- `competitor-battlecard` (`target`, `competitors`): Runs `compare_domains` to build a ranked comparison table, stack diff, and concrete moves to overtake the top-ranked domain.
- `security-review` (`domain`): Audits TLS expiry, HSTS/CSP/cookie flags, SPF/DMARC strictness, DNSSEC/CAA/MTA-STS, origin ASN exposure, and source map leaks with ready-to-apply header and DNS patches.

## RapidAPI REST API

Listing: https://rapidapi.com/shikiv-ZkrHCuwAa/api/domain-intel2 (includes a free `BASIC` tier of 100 requests/month).

Endpoints (`POST` JSON): `/v1/analyze`, `/v1/analyze/batch`, `/v1/xray`, `/v1/diff`, `/v1/remediate`, and `/v1/compare`. Full OpenAPI 3.1 specification: [`openapi.json`](./openapi.json).

```bash
curl -X POST "https://domain-intel2.p.rapidapi.com/v1/xray" \
  -H "Content-Type: application/json" \
  -H "x-rapidapi-host: domain-intel2.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -d '{"target": "stripe.com"}'
```

## n8n workflow templates

Import either JSON workflow directly into n8n and set `RAPIDAPI_KEY` in your n8n environment:

- [`n8n/domain-intel-enrichment.workflow.json`](./n8n/domain-intel-enrichment.workflow.json): Single-domain CRM & AI-readiness enrichment
- [`n8n/ai-readiness-batch-audit.workflow.json`](./n8n/ai-readiness-batch-audit.workflow.json): Parallel batch audit for up to 50 domains

## Apify Actor (Pay-Per-Event)

Actor: https://apify.com/shikitoka/domain-intel-enrichment (`$0.005` per `domain-analyzed` event; failed targets are never charged).
