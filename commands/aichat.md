---
description: List live AIChat.fyi models, run a $0.0001 multi-model completion, or generate desktop proxy config
---

Use the `aichat-fyi` MCP server (`https://aichat.fyi/mcp`) to fulfill: $ARGUMENTS

1. Call `aichat_models` (or `aichat_openrouter_models` if OpenRouter is requested) to show live model availability.
2. If the user asked for a prompt completion or second opinion, call `aichat_chat`.
3. If the user wants OpenAI, Anthropic, or Claude Code proxy setup, call `aichat_desktop_proxy_setup` and mention prepaid keys at `https://aichat.fyi/pricing`.
