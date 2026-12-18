# Voynich-Bayes x402 MCP Server

<a href="[https://mcpservers.org/servers/ajansblackgri-source/voynich-x402-mcp](https://mcpservers.org/servers/ajansblackgri-source/voynich-x402-mcp)"><img src="[https://mcpservers.org/badge.svg](https://mcpservers.org/badge.svg)" alt="Listed on mcpservers.org" /></a>
<a href="[https://agentgrade.com/s/x402.turkce-ai.com](https://agentgrade.com/s/x402.turkce-ai.com)"><img src="[https://agentgrade.com/api/badge?url=https%3A%2F%2Fx402.turkce-ai.com](https://agentgrade.com/api/badge?url=https%3A%2F%2Fx402.turkce-ai.com)" alt="AgentGrade" /></a>
<a href="[https://glama.ai/mcp/connectors/com.turkce-ai.x402/voynich-bayes-x402-mcp](https://glama.ai/mcp/connectors/com.turkce-ai.x402/voynich-bayes-x402-mcp)"><img src="[https://glama.ai/mcp/connectors/com.turkce-ai.x402/voynich-bayes-x402-mcp/badge](https://glama.ai/mcp/connectors/com.turkce-ai.x402/voynich-bayes-x402-mcp/badge)" alt="Voynich-Bayes x402 MCP server" /></a>
<a href="[https://x402-list.com/services/voynich-bayes-x402-api](https://x402-list.com/services/voynich-bayes-x402-api)">Listed on x402-list.com</a>

<a href="[https://mcprush.com/to/voynich-bayes-x402-mcp?ref=badge](https://mcprush.com/to/voynich-bayes-x402-mcp?ref=badge)"><img width="380" height="200" src="[https://mcprush.com/badge/voynich-bayes-x402-mcp/card.svg](https://mcprush.com/badge/voynich-bayes-x402-mcp/card.svg)" alt="Voynich-Bayes x402 MCP server" /></a>

Dual-chain (**Base** + **Solana** USDC) pay-per-call APIs & MCP tools (`16 modules`) for autonomous AI agents via HTTP 402 (`x402 v2`).

## Flagship: Base Token Verdict & Shareable Risk Card (`$0.018`)

Single call combining contract security, DexScreener liquidity/24h volume, optional EVM calldata check, `risk_score` (`0–100`), plain-language `summary_text`, and shareable `card_markdown`:

`GET [https://x402.turkce-ai.com/api/bundle/token-audit?address=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913](https://x402.turkce-ai.com/api/bundle/token-audit?address=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)`

## Quick Connect (Claude, Cursor & n8n)

- **Remote MCP (Streamable HTTP / SSE):** `[https://x402.turkce-ai.com/mcp](https://x402.turkce-ai.com/mcp)` (`[https://x402.turkce-ai.com/mcp/sse](https://x402.turkce-ai.com/mcp/sse)`)
- **NPX Bridge (`v2.0.0`):** `npx -y voynich-x402-mcp` (supports optional `VOYNICH_EVM_PRIVATE_KEY` for automatic Base USDC EIP-3009 signing when `viem` is installed)
- **Free Schema Previews:** `[https://x402.turkce-ai.com/preview](https://x402.turkce-ai.com/preview)`
- **Free Hourly Live Taste:** `GET [https://x402.turkce-ai.com/sample?endpoint=token-audit&input=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913](https://x402.turkce-ai.com/sample?endpoint=token-audit&input=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)` (`1 free live call/hour/IP`)
- **Delivery Proof:** Every `200 OK` API response includes `X-Voynich-Receipt-SHA256` and `X-Voynich-Timestamp` headers.

### Claude Desktop / Cursor (`npx`)
```json
{
  "mcpServers": {
    "voynich-bayes-x402": {
      "command": "npx",
      "args": ["-y", "voynich-x402-mcp"]
    }
  }
}
```

### Cursor Direct URL
```json
{
  "url": "https://x402.turkce-ai.com/mcp"
}
```

### n8n HTTP Request / MCP Client
- **Transport:** Streamable HTTP (`[https://x402.turkce-ai.com/mcp](https://x402.turkce-ai.com/mcp)`)
- **Free Discovery & Sample:** `GET [https://x402.turkce-ai.com/catalog](https://x402.turkce-ai.com/catalog)` | `GET [https://x402.turkce-ai.com/sample](https://x402.turkce-ai.com/sample)`

## Endpoints (`[https://x402.turkce-ai.com](https://x402.turkce-ai.com)`)

| Endpoint | Price (USDC) | Description |
| :--- | :--- | :--- |
| `GET /api/project-audit?domain=...&github=...` | `$0.030` | Composite DNS/SSL + website Markdown + GitHub due diligence |
| `GET /api/blob-archive/dataset?only_pruned=0&min_blobs=1&limit=250` | `$0.025` | Bulk EIP-4844 blob archive dataset export (up to 1,000 rows) |
| `GET /api/bundle/token-audit?address=...&data=...` | `$0.018` | Base token verdict, `risk_score`, `summary_text` & shareable `card_markdown` |
| `GET /api/blob-archive/range?from_slot=...&to_slot=...&limit=100` | `$0.015` | EIP-4844 blob archive slot-range query with KZG & `is_l1_pruned` |
| `GET /api/token-deep/{address}` | `$0.015` | Base token security + DexScreener liquidity & 24h volume |
| `GET /api/pdf?url=...` | `$0.012` | PDF-to-Text extractor (up to 25 pages) |
| `GET /api/youtube-transcript?url=...` | `$0.012` | YouTube video transcript extractor |
| `GET /api/x402-health?url=...` | `$0.010` | Live x402 endpoint preflight, latency & 402 challenge verifier |
| `GET /api/github-summary?repo=owner/repo` | `$0.010` | GitHub stars, license, language & README excerpt |
| `GET /api/domain-intel?domain=...` | `$0.010` | Live DNS (`A`, `MX`, `TXT`, `NS`) & TLS/SSL certificate check |
| `GET /api/calldata-check?data=...` | `$0.008` | EVM calldata & unlimited approval risk decoder (`SAFE/WARN/HIGH_RISK`) |
| `GET /api/base-tx/{tx_hash}` | `$0.008` | Base mainnet transaction receipt & gas decoder |
| `GET /api/extract?url=...` | `$0.008` | Clean Web-to-Markdown extractor (`<50ms` cached) |
| `GET /api/token-check/{address}` | `$0.005` | Fast Base token contract & honeypot check |
| `GET /api/blob/{slot}` | `$0.005` | 18-day Ethereum EIP-4844 blob archive & KZG digest |
| `GET /api/blob-archive/stats` | `$0.005` | Aggregate EIP-4844 archive stats (393K+ blobs, L1-pruned count) |

## Payment Rails (`x402 v2`)

- **Base USDC (`eip155:8453`):** `0xBCF04F2d8dCfed81dB073AB5EbBfee7c4d7acede`
- **Solana USDC (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`):** `6SZPRFCuSLLWJQNJpekKe8ocboZVzaXhSJb9n6Gtshjs`

## Discovery & Free Routes

- **MCP Endpoint:** `[https://x402.turkce-ai.com/mcp](https://x402.turkce-ai.com/mcp)`
- **Catalog:** `[https://x402.turkce-ai.com/catalog](https://x402.turkce-ai.com/catalog)`
- **OpenAPI Spec:** `[https://x402.turkce-ai.com/openapi.json](https://x402.turkce-ai.com/openapi.json)`
- **LLMs Index:** `[https://x402.turkce-ai.com/llms.txt](https://x402.turkce-ai.com/llms.txt)`
- **x402 Manifest:** `[https://x402.turkce-ai.com/.well-known/x402.json](https://x402.turkce-ai.com/.well-known/x402.json)`
- **Agora402 Manifest:** `[https://x402.turkce-ai.com/.well-known/agora402.json](https://x402.turkce-ai.com/.well-known/agora402.json)`
- **Free Sample:** `[https://x402.turkce-ai.com/sample](https://x402.turkce-ai.com/sample)`
