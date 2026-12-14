---
name: noflowers
description: Use when the user asks about NOFLOWERS vaults, Elysium mYIELD staking, Hyperliquid carry spreads, FeeSplitter keeper bounties, or EVM NGU monotonic floor vaults.
---

# NOFLOWERS Multi-Chain Yield & Keepers (`noflowers.fyi`)

Remote MCP server: `https://noflowers.fyi/mcp`
Discovery and docs: `https://noflowers.fyi/llms.txt` and `https://noflowers.fyi/.well-known/x402.json`

## Workflow

1. Call `noflowers_games_scoreboard` to review active carry, vault, and keeper opportunities.
2. Call `noflowers_carry_mixtape`, `noflowers_myield`, `noflowers_fee_keeper`, or `noflowers_ngu_evm` for deep per-strategy telemetry.
3. Call `noflowers_kelly_allocator` to combine multiple positive-EV opportunities into a single quarter-Kelly allocation.

## Live MCP Tools (7)

- `noflowers_games_scoreboard`: Live NOFLOWERS Games Scoreboard
- `noflowers_carry_mixtape`: Hyperliquid x Montra Carry EV
- `noflowers_myield`: Elysium mYIELD Vault & Staking
- `noflowers_fee_keeper`: NOFLOWERS FeeSplitter Keeper Bounty
- `noflowers_obsidian_arcade`: ElysiumSpillman Channel & Sniper Tax
- `noflowers_ngu_evm`: NGU Monotonic Floor Vaults
- `noflowers_kelly_allocator`: Quarter-Kelly Multi-Game Allocator

## Auth and Safety Rules

- Auth mode: No auth for scoreboard reads; x402 v2 USDC or NOFLOWERS settlement on paid evaluation tools.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
