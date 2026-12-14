---
description: Scan hot 37-DEX Solana LP pools, audit token safety, or compose an atomic single-tx Solana DeFi route
---

Use the `ftl-composer` MCP server (`https://ftl.holosol.xyz/mcp`) for: $ARGUMENTS

1. Call `ftl_pools_hot` or `ftl_intercompose_recipes` to inspect live pools and pre-learned atomic recipes.
2. Before recommending a token or pool, call `ftl_token_safety` to check mint authority, Token-2022 extensions, and LP depth.
3. Use `ftl_lp_zap_in`, `ftl_lp_rebalance`, or `ftl_composer_intent` only for unsigned simulated payloads and display full pre-signing disclosures.
