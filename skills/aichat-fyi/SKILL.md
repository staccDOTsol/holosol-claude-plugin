---
name: aichat-fyi
description: Use when the user wants to list self-hosted open-weight models running on aichat.fyi bare-metal GPUs, inspect JSON model catalog metadata, read HTTPS API configuration docs, or run open-weight completions.
---

# AIChat.fyi Self-Hosted Open-Weight AI Gateway (`aichat.fyi`)

Remote MCP server: https://aichat.fyi/mcp
Documentation: https://aichat.fyi/llms.txt
Privacy Policy: https://aichat.fyi/privacy

## Workflow

1. Call `aichat_models` to list self-hosted open-weight `staccs/*` models running on Dunn Creative Services bare-metal GPUs with live worker counts and Hugging Face model card links.
2. Call `aichat_openrouter_models` to retrieve standard JSON model catalog metadata for these self-hosted models.
3. Call `aichat_desktop_proxy_setup` to view standard HTTPS API endpoint configuration documentation for OpenAI-compatible SDK clients.
4. Call `aichat_chat` to run an open-weight text or multimodal completion on our self-hosted GPUs.

## Disclosures and Safety Rules

- First-party infrastructure: all inference runs strictly on Dunn Creative Services self-hosted open-weight models and never proxies or resells third-party commercial AI API credentials.
- Non-custodial: never asks for private keys or seed phrases, and never builds or signs cryptocurrency transactions.
- Metered calls return standard HTTP 402 pricing metadata unless accompanied by a prepaid key (`hs_*`) from https://aichat.fyi/pricing or a free micro-PoW challenge token.
