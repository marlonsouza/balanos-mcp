# Balanos Remote MCP Server

Remote **Model Context Protocol (MCP)** server for **preventive application security & defense-in-depth design** directly inside **Cursor**, **Claude Code**, **Antigravity**, and **VS Code**.

Unlike reactive code scanners, `balanos-mcp` helps developers and AI agents design secure API routes, applied cryptography, layered CVE mitigations, and AI guardrails *before* shipping to production.

- **Endpoint:** `https://mcp.balanos.dev/mcp` (JSON-RPC 2.0 over HTTP)
- **Portal & API Key:** https://balanos.dev/mcp
- **Pricing:** Balanos Pro (`$9.90/mo` — 1,000 monthly calls via Stripe)

## Exposed MCP Tools

| Tool | Category | Description |
| :--- | :--- | :--- |
| `balanos_threat_model` | Architecture & Routes | STRIDE threat modeling, OWASP API Top 10 route design (BOLA, CORS, rate limits, `/admin`), and 3-layer defense-in-depth recommendations. |
| `balanos_crypto_advisor` | Applied Cryptography | Battle-tested algorithm selection (`Argon2id`, `AES-256-GCM + KMS`, `Ed25519`, `HMAC-SHA256`) and post-quantum crypto-agility guidance. |
| `balanos_mitigate_cve` | CVEs & Controls | Layered mitigation strategies with compensating WAF/IAM/monitoring controls while vendor patches are pending. |
| `balanos_ai_review` | AI & Agents | OWASP LLM Top 10 & MITRE ATLAS security review for AI agents (indirect prompt injection, excessive agency, sensitive data exposure). |

## Quick Setup (Cursor / Claude Code / Antigravity / VS Code)

1. Subscribe and receive your API key automatically by email at **https://balanos.dev/mcp**.
2. Add the following configuration to your MCP settings:

```json
{
  "mcpServers": {
    "balanos": {
      "url": "https://mcp.balanos.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_BALANOS_API_KEY"
      }
    }
  }
}
```

## Support

- Portal & Live Threat Radar: https://balanos.dev
- Remote MCP & Subscription: https://balanos.dev/mcp
- Email: dev.quero.money@gmail.com
