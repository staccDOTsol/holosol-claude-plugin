---
name: staccgoldmine
description: Use when the user asks for live Kash mainnet prediction market EV scans, curve math, slippage-aware Kelly sizing, opportunity beacons, or unsigned Kash play transaction construction.
---

# Stacc Goldmine Kash EV Scanner (`staccgoldmine.fun`)

Remote MCP server: `https://staccgoldmine.fun/mcp`
Discovery and docs: `https://staccgoldmine.fun/llms.txt` and `https://staccgoldmine.fun/.well-known/x402.json`

## Workflow

1. Call `goldmine_hot_plays` and `goldmine_games_scoreboard` to view live mainnet Kash opportunities.
2. Call `goldmine_game_ev_calc` to verify exact curve EV bps after fees and price impact.
3. Call `goldmine_game_kelly_allocator` to compute slippage-aware stake sizing.
4. Call `goldmine_game_play_tx` only when the user requests an unsigned Solana transaction payload.

## Live MCP Tools (8)

- `goldmine_games_scoreboard`: Kash Verifiable Games Scoreboard
- `goldmine_game_ev_calc`: Kash L2 Curve EV Calculator
- `goldmine_game_kelly_allocator`: Slippage Aware Kelly Capital Allocator
- `goldmine_game_play_tx`: Unsigned Solana Kash Play Builder
- `goldmine_hot_plays`: Live Mainnet Kash Hot Plays
- `goldmine_beacon`: Unsigned Opportunity Beacon Feed
- `goldmine_rpc_health`: Solana Multi RPC Pool Health
- `goldmine_tx_catalog`: Unsigned Solana Transaction Action Catalog

## Auth and Safety Rules

- Auth mode: No auth for scoreboard, hot plays, beacon, and health reads; x402 v2 USDC on paid EV/Kelly/builder calls.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
