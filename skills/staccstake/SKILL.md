---
name: staccstake
description: Use when the user asks to compare toroSOL, stacSOL, and native SOL staking yields, inspect live Sanctum SP12tWFx pool backing, fetch a toroSOL mint Blink, or run stake-carry Kelly sizing.
---

# staccstake.fun Up-Only LST Hub (`staccstake.fun`)

Remote MCP server: `https://staccstake.fun/mcp`
Discovery and docs: `https://staccstake.fun/llms.txt` and `https://staccstake.fun/.well-known/x402.json`

## Workflow

1. Call `staccstake_live_telemetry` for live mainnet toroSOL and stacSOL NAV floors, backed SOL, and epoch inflation.
2. Call `staccstake_games_scoreboard` to inspect verifiable carry metrics.
3. Call `staccstake_stake_carry` to compute deterministic carry comparison and sizing.
4. Call `staccstake_torosol_mint_blink` to provide the non-custodial Solana Actions v2.4 mint card.

## Live MCP Tools (4)

- `staccstake_live_telemetry`: Live toroSOL & stacSOL Mainnet Telemetry
- `staccstake_games_scoreboard`: staccstake Verifiable Scoreboard (holosol.game.v1)
- `staccstake_torosol_mint_blink`: toroSOL 0% NAV Mint Solana Action v2.4 Card
- `staccstake_stake_carry`: Up-Only LST Stake-Carry & Kelly Sizing ($0.0005 x402)

## Auth and Safety Rules

- Auth mode: No auth for live telemetry, scoreboard, and Blink card tools; $0.0005 x402 v2 USDC for stake-carry calculator.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
