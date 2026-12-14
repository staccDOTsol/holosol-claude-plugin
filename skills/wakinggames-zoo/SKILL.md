---
name: wakinggames-zoo
description: Use when the user wants to hatch deterministic 10-locus diploid Mendelian creatures, inspect lineage trees, preview genetics crosses, or view arena leaderboards in Waking Games Zoo.
---

# Waking Games Zoo Mendelian Hatchery

## Workflow

1. Call `zoo_hatch_starter` to hatch a free deterministic 10-locus diploid Mendelian starter creature persisted anonymously.
2. Call `zoo_leaderboard` or `zoo_get_creature` to inspect top creatures, 6 derived stats, rarity tiers, and lineage trees.
3. Call `zoo_breed_preview` to compute exact Mendelian inheritance probabilities for two parents without modifying stored state.
4. Metered tools (`zoo_duel_x402`, `zoo_breed_x402`) persist turn-based game duels or phenotype lore when accompanied by a prepaid key or verified external receipt, and return HTTP 402 pricing metadata otherwise.

## Disclosures

- Pure genetics simulation and entertainment game that creates and updates anonymous creature and duel records.
- Never initiates, prepares, signs, or submits cryptocurrency transactions and collects no personal data.
