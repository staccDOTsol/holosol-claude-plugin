---
name: gameception
description: Use when the user wants a unified ranking across all verifiable ecosystem games, a cross-arena quarter-Kelly capital allocation, Qwencoin QWork evaluation, or cross-game atomic combo quotes.
---

# Gameception Verifiable Meta-Arena (`gameception.games`)

Remote MCP server: `https://gameception.games/mcp`
Discovery and docs: `https://gameception.games/llms.txt` and `https://gameception.games/.well-known/x402.json`

## Workflow

1. Call `gameception_scoreboard` to fetch all 25 live aggregated games and live EV bps rankings.
2. Call `gameception_meta_allocator` to compute a bankroll-bounded quarter-Kelly split (allocates $0 to zero or negative EV games).
3. Call `gameception_wave0_eval`, `gameception_qwencoin_eval`, or `gameception_combo_quote` for specific vertical deep dives.

## Live MCP Tools (5)

- `gameception_scoreboard`: Live Cross-Arena Verifiable Game Scoreboard
- `gameception_meta_allocator`: Cross-Arena Quarter-Kelly Meta Allocator
- `gameception_wave0_eval`: Evaluate Live Wave 0 EVM & Solana Game
- `gameception_qwencoin_eval`: Evaluate Qwencoin QWork & Inference Arb
- `gameception_combo_quote`: Quote Cross-Game Atomic Intercomposition

## Auth and Safety Rules

- Auth mode: No auth for scoreboard reads; 5 free trials/IP/24h then $0.0005 to $0.001 x402 v2 USDC.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
