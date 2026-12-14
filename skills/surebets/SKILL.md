---
name: surebets
description: Use when the user wants to scan live arbitrage surebets, compute deterministic dutching stake splits across odds, inspect sharp EV edges, or evaluate mainnet Blender binary pm-AMM pools.
---

# Surebets.fun Sharp EV & Dutching (`surebets.fun`)

Remote MCP server: `https://surebets.fun/mcp`
Discovery and docs: `https://surebets.fun/llms.txt` and `https://surebets.fun/.well-known/x402.json`

## Workflow

1. Call `surebets_games_scoreboard` to check active EV and arbitrage baseline metrics.
2. Call `surebets_live_scan` or `surebets_ev_scanner` to surface live positive-EV or arbitrage legs.
3. Call `surebets_dutch_split` to compute exact deterministic stake allocations across outcome legs.
4. Call `surebets_blender_binary` when evaluating on-chain Blender binary pm-AMM markets.

## Live MCP Tools (5)

- `surebets_games_scoreboard`: Live Verifiable Surebets Games Scoreboard
- `surebets_blender_binary`: Inspect Mainnet Blender Binary pm-AMM
- `surebets_live_scan`: Scan Live Positive EV Surebets
- `surebets_dutch_split`: Compute Deterministic Dutching Stake Split
- `surebets_ev_scanner`: Scan Single Leg Sharp EV Edges

## Auth and Safety Rules

- Auth mode: No auth for scoreboard reads; x402 v2 USDC on paid live scans and dutching splits.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
