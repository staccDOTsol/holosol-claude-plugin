---
name: starswar
description: Use when the user asks about Stars War pot state, key dividend math, last-bidder sniping, dividend claims, or toroSOL x Stars War dual-yield strategies.
---

# Stars War On-Chain Arena (`starswar.holosol.xyz`)

Remote MCP server: `https://starswar.holosol.xyz/mcp`
Discovery and docs: `https://starswar.holosol.xyz/llms.txt` and `https://starswar.holosol.xyz/.well-known/x402.json`

## Workflow

1. Call `starswar_scoreboard` to read live round pot size, key price, and countdown state.
2. Call `starswar_torosol_combo` and `starswar_kelly_allocator` to check expected value and conservative sizing.
3. Call `starswar_buy_keys`, `starswar_snipe_bid`, or `starswar_claim_dividends` only when the user asks for unsigned transaction payloads.

## Live MCP Tools (6)

- `starswar_scoreboard`: Live Stars War Arena Scoreboard
- `starswar_snipe_bid`: Stars War Last-Bidder Snipe Builder
- `starswar_buy_keys`: Early-Key Dividend Multi-Key Buy Builder
- `starswar_claim_dividends`: On-Chain Stars War Dividend Claim Builder
- `starswar_torosol_combo`: toroSOL and Stars War Dual-Yield Combo
- `starswar_kelly_allocator`: Fractional-Kelly Bankroll Split Allocator

## Auth and Safety Rules

- Auth mode: No auth for scoreboard reads; x402 v2 USDC on paid strategy and unsigned builder tools.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
