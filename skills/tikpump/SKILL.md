---
name: tikpump
description: Use when the user wants live Solana launch velocity derivatives, trending R2 AI clip metadata, 9:16 vertical SVG trend card generation, or Solana Actions v2.4 launch Blinks.
---

# TikPump Live Launch Feed (`tikpump.video`)

Remote MCP server: `https://tikpump.video/mcp`
Discovery and docs: `https://tikpump.video/llms.txt` and `https://tikpump.video/.well-known/x402.json`

## Workflow

1. Call `tikpump_feed_live` to inspect active vertical Solana launches and R2 AI trend clips.
2. Call `tikpump_trends_velocity` ($0.001 x402 v2 USDC) to compute finite-difference velocity, acceleration, and jerk rankings.
3. Call `tikpump_clip_card` ($0.01 x402 v2 USDC) to generate a 9:16 SVG trend card and metadata.
4. Call `tikpump_launch_blink` to surface the non-custodial Solana Actions v2.4 Blink URL.

## Live MCP Tools (4)

- `tikpump_feed_live`: Read Live 9:16 Solana Launch Feed
- `tikpump_trends_velocity`: Rank Live Trend Velocity Derivatives
- `tikpump_clip_card`: Synthesize 9:16 AI Trend Clip Card
- `tikpump_launch_blink`: Get Solana Action Blink For Clip

## Auth and Safety Rules

- Auth mode: No auth for live feed and Blink tools; $0.001 to $0.01 x402 v2 USDC (after free trials) for velocity derivatives and clip card synthesis.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
