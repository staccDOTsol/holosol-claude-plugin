---
name: lping
description: Use when the user wants to rank Solana LP pools by net APR, analyze LP fee migration opportunities, plan Meteora DLMM bin ranges, or size liquidity allocations.
---

# LPing.fun Solana LP Fee Optimizer (`lping.fun`)

Remote MCP server: `https://lping.fun/mcp`
Discovery and docs: `https://lping.fun/llms.txt` and `https://lping.fun/.well-known/x402.json`

## Workflow

1. Call `lping_games_scoreboard` to inspect current live LP strategy metrics and pool baselines.
2. Call `lping_fee_gobbler` to rank top Solana pools by net APR after fee tier and volume weighting.
3. Call `lping_meteora_dlmm_range` or `lping_lp_migrate_arb` to compute concrete bin widths or migration edge.
4. Call `lping_kelly_allocator` to size capital conservatively with fractional-Kelly risk bounds.

## Live MCP Tools (5)

- `lping_games_scoreboard`: Fetch Live Solana LP Games Scoreboard
- `lping_fee_gobbler`: Rank Solana LP Pools by Net APR
- `lping_lp_migrate_arb`: Analyze 0.01% Gobbler LP Migration Arb
- `lping_meteora_dlmm_range`: Compute Meteora DLMM Bin Range Plan
- `lping_kelly_allocator`: Plan Fractional Kelly Solana LP Allocation

## Auth and Safety Rules

- Auth mode: No auth for scoreboard reads; x402 v2 USDC or X-Holosol-Session on paid optimization calculators.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
