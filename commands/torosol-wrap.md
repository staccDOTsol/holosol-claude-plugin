---
description: Inspect live toroSOL Sanctum StakePool NAV, /wrap Token-2022 launchpad assets, or quote mint and swap routes
---

Use the `torosol` MCP server (`https://torosol.fun/mcp`) for: $ARGUMENTS

1. Call `get_protocol_state` and `list_assets` to report live toroSOL NAV floor, backing SOL, and active `/wrap` assets.
2. If a trade, mint, or exit is requested, call `quote_route` or `quote_exit` first before preparing any unsigned transaction (`prepare_mint_torosol`, `prepare_wrap_trade`, `prepare_wrap_launch`).
3. Include exact fees, slippage, and destination disclosures beside any unsigned transaction.
