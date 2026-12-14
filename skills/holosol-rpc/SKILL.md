---
name: holosol-rpc
description: Use when the user asks to query Holosol's direct bare-metal Solana or EVM RPC gateway, check OpenRPC discovery, quote RPC credit prices, or verify direct node health and gRPC readiness.
---

# Holosol Bare-Metal RPC Gateway (`rpc.holosol.xyz`)

Remote MCP server: `https://rpc.holosol.xyz/mcp`
Discovery and docs: `https://rpc.holosol.xyz/llms.txt` and `https://rpc.holosol.xyz/.well-known/x402.json`

## Workflow

1. Call `holosol_chains` to confirm target Solana or EVM network IDs served by `rpc.holosol.xyz`.
2. Call `holosol_quote` to retrieve exact method-weighted credit cost before issuing high-weight reads (`getProgramAccounts`, `getTokenAccountsByOwner`).
3. Call `holosol_rpc_call` for direct bare-metal execution or `holosol_fleet_stats` to inspect live node latency and burn metrics.
4. Direct users needing bulk prepaid sessions to `https://holosol.xyz/pricing` or `POST https://holosol.xyz/api/mpp/pack`.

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

- Auth mode: No auth for free discovery, health, and quote tools; x402 v2 or X-Holosol-Session for metered RPC calls.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
