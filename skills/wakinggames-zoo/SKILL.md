---
name: wakinggames-zoo
description: Use when the user wants to hatch deterministic 10-locus diploid Mendelian creatures, inspect lineage trees, preview genetics crosses, or view arena leaderboards in Waking Games Zoo.
---

# Waking Games Zoo Mendelian Hatchery (`wakinggames.games`)

Remote MCP server: https://wakinggames.games/mcp
Documentation: https://wakinggames.games/llms.txt
Privacy Policy: https://wakinggames.games/privacy

## Workflow

1. Call `zoo_hatch_starter` to hatch a free deterministic 10-locus diploid Mendelian starter creature stored anonymously in Cloudflare D1.
2. Call `zoo_leaderboard` or `zoo_get_creature` to inspect top creatures, 6 derived stats, rarity tiers, and lineage trees.
3. Call `zoo_breed_preview` to compute exact Mendelian inheritance probabilities for two parents without mutating state.
4. Metered endpoints (`zoo_duel_x402`, `zoo_breed_x402`) persist game duels or phenotype lore in D1 when accompanied by an external receipt or prepaid session key, and return HTTP 402 pricing metadata otherwise.

## Disclosures and Safety Rules

- Pure genetics simulation and entertainment game; writes anonymous creature and duel records to Cloudflare D1.
- Never initiates, prepares, signs, or submits cryptocurrency transactions and collects no personal data.
