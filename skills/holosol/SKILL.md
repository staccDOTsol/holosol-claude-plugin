---
name: holosol
description: Use when the user needs 14-chain Solana or EVM JSON-RPC calls, dynamic RPC credit quotes, fleet telemetry, cross-chain bridge quotes, Token-2022 x402 verification, or Holosol prepaid session and MPP pack pricing.
---

# Holosol 14-Chain SuperRPC (`holosol.xyz`)

Remote MCP server: `https://holosol.xyz/mcp`
Discovery and docs: `https://holosol.xyz/llms.txt` and `https://holosol.xyz/.well-known/x402.json`

## Workflow

1. Call `holosol_chains` to verify supported CAIP-2 IDs and chain endpoints across all 14 Solana and EVM networks.
2. Call `holosol_quote` or `holosol_pricing` to inspect real-time dynamic credit pricing and prepaid packs ($0.01 micro through $99 scale via Stripe Checkout, USDC, or Base/Tempo MPP at `POST https://holosol.xyz/api/mpp/pack`).
3. Call `holosol_rpc_call` for free probes (`getHealth`, `getVersion`, `eth_chainId`, `rpc.discover`) or metered JSON-RPC execution.
4. Call `holosol_bridge_quote` to compare live Relay.link and deBridge DLN cross-chain routes before quoting execution.

## Live MCP Tools (12)

- `holosol_claim_session`: Claim Universal 14-Chain RPC Session
- `holosol_chains`: List 14 Supported Blockchain Networks
- `holosol_quote`: Quote Dynamic RPC Credit Price
- `holosol_funnel`: Inspect Live x402 Conversion Funnel
- `holosol_rpc_call`: Execute 14-Chain JSON-RPC Call
- `holosol_pricing`: Get Live RPC Pricing & API Keys
- `holosol_fleet_stats`: Read Live Bare-Metal Fleet Telemetry
- `holosol_arena_games`: List Live Positive-EV Ecosystem Games
- `holosol_arena_allocate`: Compute Fractional-Kelly Arena Allocation
- `holosol_bridge_quote`: Compare Cross-Chain Bridge Quotes
- `holosol_read_x402_t22`: Verify On-Chain Token-2022 x402 Terms
- `holosol_rpc_quote`: Quote Dynamic RPC Price (Alias)

## Auth and Safety Rules

- Auth mode: No auth for free discovery, quote, chain, and probe tools; optional X-Holosol-Session or x402 v2 payment on metered calls.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
