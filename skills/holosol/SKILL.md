---
name: holosol
description: Use when the user wants to inspect Holosol 14-chain Solana and EVM JSON-RPC networks, quote dynamic RPC credit pricing, compare read-only cross-chain bridge fees, or check bare-metal fleet telemetry.
---

# Holosol 14-Chain SuperRPC (`holosol.xyz`)

Remote MCP server: https://holosol.xyz/mcp
Documentation: https://holosol.xyz/llms.txt
Privacy Policy: https://holosol.xyz/privacy

## Workflow

1. Call `holosol_chains` to list all 14 supported Solana and EVM networks.
2. Call `holosol_pricing` or `holosol_quote` to inspect real-time dynamic RPC credit pricing.
3. Call `holosol_rpc_call` for free JSON-RPC health/version probes or metered pricing metadata.
4. Call `holosol_bridge_quote` for read-only cross-chain route fee and ETA comparisons (quote data only; never builds or signs transactions).
5. Call `holosol_fleet_stats` or `holosol_arena_games` for live public infrastructure telemetry.

## Disclosures and Safety Rules

- Informational infrastructure, telemetry, and mathematical modeling only. Output is not professional financial or investment advice.
- Non-custodial: none of these tools request private keys, seed phrases, or build, sign, or submit cryptocurrency transactions.
- Metered endpoints return standard HTTP 402 pricing metadata unless accompanied by a prepaid session key (`hs_*`) obtained at https://holosol.xyz/pricing or an external receipt.
