---
name: aichat-fyi
description: Use when the user wants to list self-hosted open-weight models running on bare-metal GPUs, inspect JSON model catalog metadata, read API configuration documentation, or run open-weight completions.
---

# AIChat Self-Hosted Open-Weight Gateway

## Workflow

1. Call `aichat_models` to list self-hosted open-weight models running on Dunn Creative Services bare-metal GPUs with live worker counts and quantization specs.
2. Call `aichat_openrouter_models` to retrieve standard JSON model catalog metadata for these self-hosted models.
3. Call `aichat_desktop_proxy_setup` to view API endpoint configuration documentation for compatible SDK clients.
4. Call `aichat_chat` to run an open-weight text or multimodal completion on our self-hosted GPUs.

## Disclosures

- First-party infrastructure: all inference runs strictly on Dunn Creative Services self-hosted open-weight models and never resells third-party commercial AI API credentials.
- Non-custodial: never asks for private keys or seed phrases, and never builds or signs cryptocurrency transactions.
- Metered completions return HTTP 402 pricing metadata unless accompanied by a prepaid session key or free proof-of-work challenge token.
