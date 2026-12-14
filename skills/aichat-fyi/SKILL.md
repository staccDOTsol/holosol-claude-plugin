---
name: aichat-fyi
description: Use when the user wants to compare available open or frontier AI models, run cross-model second opinions, inspect OpenRouter catalogs, or configure a Claude Code or desktop proxy against aichat.fyi.
---

# AIChat.fyi Multi-Model Gateway (`aichat.fyi`)

Remote MCP server: `https://aichat.fyi/mcp`
Discovery and docs: `https://aichat.fyi/llms.txt` and `https://aichat.fyi/.well-known/x402.json`

## Workflow

1. Call `aichat_models` or `aichat_openrouter_models` to list live models and pricing tiers.
2. Call `aichat_chat` for fast multi-model inference or second-opinion checks ($0.0001 per paid call via x402 v2 or `hs_*` prepaid key).
3. Call `aichat_desktop_proxy_setup` when the user wants drop-in OpenAI, Anthropic, or Claude Code base URL configuration.
4. Point users buying bulk credits to `https://aichat.fyi/pricing` ($1 Try through $99 Scale packs).

## Live MCP Tools (4)

- `aichat_models`: List Live AI Models
- `aichat_chat`: Run Multimodal AI Chat
- `aichat_desktop_proxy_setup`: Generate Desktop Proxy Setup
- `aichat_openrouter_models`: List OpenRouter Model Catalog

## Auth and Safety Rules

- Auth mode: No auth for model catalog and proxy setup tools; $0.0001 x402 v2 USDC or Holosol prepaid key (`hs_*`) for paid chat completions.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
