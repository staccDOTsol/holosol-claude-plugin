---
name: wakinggames-zoo
description: Use when the user wants to hatch a free Zoo starter creature, inspect creature genetics or lineage, check the arena leaderboard, preview Mendelian breeding, or run paid x402 arena duels or AI phenotype fusion.
---

# Waking Games Zoo Hatchery & Arena (`wakinggames.games`)

Remote MCP server: `https://wakinggames.games/mcp`
Discovery and docs: `https://wakinggames.games/llms.txt` and `https://wakinggames.games/.well-known/x402.json`

## Workflow

1. Call `zoo_hatch_starter` to hatch a free 10-locus Mendelian starter creature persisted to D1.
2. Call `zoo_get_creature` and `zoo_leaderboard` to inspect stats (`POW`, `SPD`, `INT`, `DEF`, `LIF`, `CHA`), rarity tier, lineage, and arena rankings.
3. Call `zoo_breed_preview` to evaluate Mendelian inheritance before paying.
4. Call `zoo_duel_x402` or `zoo_breed_x402` ($0.01 x402 v2 USDC) to run verifiable 6-round arena duels or AI phenotype fusion.

## Live MCP Tools (6)

- `zoo_hatch_starter`: Hatch Free Starter Egg
- `zoo_leaderboard`: Get Zoo Arena Leaderboard
- `zoo_get_creature`: Inspect Creature Phenotype and Lineage
- `zoo_breed_preview`: Compute Mendelian Breed Outcome
- `zoo_duel_x402`: Run Paid Arena Duel via x402
- `zoo_breed_x402`: Run Paid AI Phenotype Fusion via x402

## Auth and Safety Rules

- Auth mode: No auth for starter egg hatching, leaderboard, creature inspection, and breed previews; $0.01 x402 v2 USDC for paid duels and AI fusion.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
