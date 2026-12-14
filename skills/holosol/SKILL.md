---
name: holosol
description: Use when the user wants to inspect Holosol 14-chain Solana and EVM JSON-RPC networks, quote dynamic RPC credit pricing, compare read-only cross-chain bridge fees, or check bare-metal fleet telemetry.
---

# Holosol 14-Chain SuperRPC

## Workflow

1. Call `holosol_chains` to list all 14 supported Solana and EVM networks.
2. Call `holosol_pricing` or `holosol_quote` to inspect real-time dynamic RPC credit pricing.
3. Call `holosol_rpc_call` for free JSON-RPC health and version probes or metered pricing quotes.
4. Call `holosol_bridge_quote` for read-only cross-chain route fee and ETA comparisons (quote data only; never builds or signs transactions).
5. Call `holosol_fleet_stats` or `holosol_arena_games` for live public infrastructure telemetry.

## Disclosures

- Informational infrastructure telemetry and mathematical modeling only; not professional financial or investment advice.
- Non-custodial: never requests private keys or seed phrases, and never constructs, signs, or submits cryptocurrency transactions.
- Metered endpoints return standard HTTP 402 pricing metadata unless accompanied by a prepaid session key or verified external receipt.
