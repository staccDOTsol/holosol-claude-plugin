---
description: Compare live mainnet toroSOL, stacSOL, and native SOL staking yields with deterministic carry sizing
---

Use the `staccstake` MCP server (`https://staccstake.fun/mcp`) for: $ARGUMENTS

1. Call `staccstake_live_telemetry` to fetch live mainnet Sanctum SP12tWFx backing, NAV floors, and epoch inflation.
2. Call `staccstake_stake_carry` for deterministic carry comparison and Kelly sizing.
3. Call `staccstake_torosol_mint_blink` if the user wants the non-custodial 0% direct NAV mint Action card.
