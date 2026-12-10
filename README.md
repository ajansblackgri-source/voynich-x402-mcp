# Voynich-Bayes x402 MCP Server

<a href="https://mcpservers.org/servers/ajansblackgri-source/voynich-x402-mcp"><img src="https://mcpservers.org/badge.svg" alt="Listed on mcpservers.org" /></a>
<a href="https://agentgrade.com/s/x402.turkce-ai.com"><img src="https://agentgrade.com/api/badge?url=https%3A%2F%2Fx402.turkce-ai.com" alt="AgentGrade" /></a>

<a href="https://mcprush.com/to/voynich-bayes-x402-mcp?ref=badge"><img width="380" height="200" src="https://mcprush.com/badge/voynich-bayes-x402-mcp/card.svg" alt="Voynich-Bayes x402 MCP server" /></a>

Dual-chain (**Base** + **Solana** USDC) pay-per-call APIs & MCP tools for autonomous AI agents via HTTP 402 (`x402 v2`).

## Quick Start (MCP)

Run via npx: `npx -y voynich-x402-mcp`

- **Free Schema Previews:** `https://x402.turkce-ai.com/preview`
- **Delivery Proof:** Every `200 OK` API response includes `X-Voynich-Receipt-SHA256` and `X-Voynich-Timestamp` headers.

## Endpoints (`https://x402.turkce-ai.com`)

| Endpoint | Price (USDC) | Description |
| :--- | :--- | :--- |
| `GET /api/project-audit?domain=...&github=...` | `$0.030` | Composite DNS/SSL + website Markdown + GitHub due diligence |
| `GET /api/extract?url=...` | `$0.008` | Clean Web-to-Markdown extractor (`<50ms` cached) |
| `GET /api/pdf?url=...` | `$0.012` | PDF-to-Text extractor (up to 25 pages) |
| `GET /api/youtube-transcript?url=...` | `$0.012` | YouTube video transcript extractor |
| `GET /api/github-summary?repo=owner/repo` | `$0.010` | GitHub stars, license, language & README excerpt |
| `GET /api/domain-intel?domain=...` | `$0.010` | Live DNS (`A`, `MX`, `TXT`, `NS`) & TLS/SSL certificate check |
| `GET /api/token-deep/{address}` | `$0.015` | Base token security + DexScreener liquidity & 24h volume |
| `GET /api/token-check/{address}` | `$0.005` | Fast Base token contract & honeypot check |
| `GET /api/base-tx/{tx_hash}` | `$0.008` | Base mainnet transaction receipt & gas decoder |
| `GET /api/blob/{slot}` | `$0.005` | 18-day Ethereum EIP-4844 blob archive & KZG digest |

## Discovery & Free Routes

- **MCP SSE:** `https://x402.turkce-ai.com/mcp`
- **Catalog:** `https://x402.turkce-ai.com/catalog`
- **LLMs Index:** `https://x402.turkce-ai.com/llms.txt`
- **x402 Manifest:** `https://x402.turkce-ai.com/.well-known/x402`
- **Free Sample:** `https://x402.turkce-ai.com/sample`
