---
description: Inspect Holosol 14-chain SuperRPC networks, quote dynamic x402 credit pricing, or execute a free RPC probe
---

Use the `holosol` (or `holosol-rpc`) MCP server to help with the user's request: $ARGUMENTS

1. If the user named a Solana or EVM method, call `holosol_quote` first to show live dynamic break-even credit cost and USD price.
2. For free probes (`getHealth`, `getVersion`, `eth_chainId`, `rpc.discover`), call `holosol_rpc_call` directly.
3. For network discovery or prepaid keys, call `holosol_chains` or `holosol_pricing` and surface `https://holosol.xyz/pricing` and `POST https://holosol.xyz/api/mpp/pack` cleanly.
4. Keep output concise with live numbers first.
