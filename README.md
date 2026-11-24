# Domain Intel — Company, Tech-Stack & AI-Readiness Enrichment

[![RapidAPI](https://img.shields.io/badge/RapidAPI-Domain%20Intel-0055FF?style=flat-square)](https://rapidapi.com/shikiv-ZkrHCuwAa/api/domain-intel2)
[![Apify](https://img.shields.io/badge/Apify-Actor-97D700?style=flat-square)](https://apify.com/shikitoka/domain-intel-enrichment)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-7C3AED?style=flat-square)](https://mcp-domain-intel.nandaleoardana.workers.dev/mcp)
[![Live Checker](https://img.shields.io/badge/Live%20Demo-Web%20Checker-10B981?style=flat-square)](https://rapidapi-domain-intel.nandaleoardana.workers.dev/)

Lightweight domain enrichment for **B2B Lead Research, Tech-Stack Detection, and AI-Readiness Audits** — powered by a private edge engine (no headless browser overhead).

> **Try it live**: [Interactive Domain & AI-Readiness Checker](https://rapidapi-domain-intel.nandaleoardana.workers.dev/?domain=stripe.com)  
> **Embeddable SVG Badge**: `![AI Readiness](https://rapidapi-domain-intel.nandaleoardana.workers.dev/badge/YOURDOMAIN.com.svg)`  
> [![AI Readiness](https://rapidapi-domain-intel.nandaleoardana.workers.dev/badge/stripe.com.svg)](https://rapidapi-domain-intel.nandaleoardana.workers.dev/?domain=stripe.com)

## What It Extracts

- **Company & Brand**: `title`, `description`, OpenGraph (`og:title`, `og:description`, `og:image`, `og:siteName`), `JSON-LD`, public `emails`, and `socialLinks` (LinkedIn, X/Twitter, GitHub, YouTube, Instagram, Facebook).
- **100+ Tech-Stack Signatures**: Next.js, Nuxt, Astro, Cloudflare, Vercel, Shopify, Webflow, HubSpot, Salesforce, Stripe, PostHog, Intercom, Sentry, and more.
- **Key Company Pages**: Automatic detection of `/pricing`, `/careers`, and `/docs`.
- **AI-Readiness & Discovery**: Checks `/robots.txt`, `/sitemap.xml` URL count, `/llms.txt`, and `/openapi.json`.
- **DNS & TLS**: Email provider detection (Google Workspace, Microsoft 365, Zoho, Proton, Fastmail, Cloudflare Email Routing), `SPF`/`DMARC`, and SSL/TLS issuer & expiry.
- **Derived `signals`**: Ready-to-filter `aiReadinessScore` (0–100), `hasPricingPage`, `isHiring`, `hasDocs`, `hasPublicEmail`, `hasSocialPresence`, and `isEnterpriseEmail`.

---

## 1. Use via RapidAPI (REST API)

- **RapidAPI Listing**: https://rapidapi.com/shikiv-ZkrHCuwAa/api/domain-intel2
- **Free Tier**: 100 requests/month (`BASIC`)

```bash
curl -X POST "https://domain-intel2.p.rapidapi.com/v1/analyze" \
  -H "Content-Type: application/json" \
  -H "x-rapidapi-host: domain-intel2.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY" \
  -d '{"target": "stripe.com"}'
```

OpenAPI specification: [`openapi.json`](./openapi.json)

---

## 2. Use via Hosted MCP (Claude, Cursor, Windsurf, Antigravity)

Add the remote Streamable HTTP MCP server from [`mcp_config.json`](./mcp_config.json):

```json
{
  "mcpServers": {
    "domain-intel": {
      "url": "https://mcp-domain-intel.nandaleoardana.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_API_KEY"
      }
    }
  }
}
```

Available MCP tools:
- `analyze_domain`: Enrich a single domain or URL.
- `analyze_domains_batch`: Enrich up to 50 domains in parallel.

---

## 3. Use via Free n8n Workflow Templates

Import either ready-to-run workflow JSON into n8n (includes Sticky Notes & Error Trigger):

- [`n8n/domain-intel-enrichment.workflow.json`](./n8n/domain-intel-enrichment.workflow.json) — Single domain CRM & AI-readiness enrichment
- [`n8n/ai-readiness-batch-audit.workflow.json`](./n8n/ai-readiness-batch-audit.workflow.json) — Batch audit up to 50 domains in parallel

Set `RAPIDAPI_KEY` in your n8n environment variables and run.

---

## 4. Use via Apify Actor (Pay-Per-Event)

- **Apify Actor**: https://apify.com/shikitoka/domain-intel-enrichment
- **Pricing**: `$0.005` per successfully analyzed domain (`domain-analyzed` event; failed targets are not charged).
