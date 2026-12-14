---
name: ftl-composer
description: Use when the user wants to scan hot Solana LP pools, inspect wallet holdings or token safety, decode Solana program IDLs, diagnose failed Solana transactions, or compile unsigned atomic multi-DEX LP zap or rebalance transactions.
---

# FTL Solana DeFi Composer (`ftl.holosol.xyz`)

Remote MCP server: `https://ftl.holosol.xyz/mcp`
Discovery and docs: `https://ftl.holosol.xyz/llms.txt` and `https://ftl.holosol.xyz/.well-known/x402.json`

## Workflow

1. Call `ftl_pools_hot` or `ftl_wallets_top_lps` to discover high-velocity Solana liquidity pools and top LP positions.
2. Call `ftl_token_safety` and `ftl_holdings_xray` to audit mint authority, Token-2022 transfer fees, and liquidity depth before suggesting a position.
3. Call `ftl_intercompose_recipes` or `ftl_search_tools` to locate pre-learned fleet and DEX atomic recipes (including `/wrap` cook-burn-crank and Orca kitchen routes).
4. Call `ftl_lp_zap_in`, `ftl_lp_rebalance`, or `ftl_composer_intent` to generate simulated unsigned transaction payloads and present exact disclosures before any wallet signing.

## Live MCP Tools (32)

- `ftl_lp_zap_in`: Build atomic 1-tx Solana LP zap-in via lp-zap v4
- `ftl_lp_zap_out`: Build 1-tx atomic Solana LP zap-out to SOL or USDC
- `ftl_lp_rebalance`: Rebalance Solana CLMM or DLMM LP range atomically
- `ftl_lp_migrate`: Migrate Solana LP atomically across 37 DEX venues
- `ftl_composer_intent`: Compile Solana intent into simulated atomic lp-zap v0 tx
- `ftl_composer_batch`: Compose up to 8 Solana CPI steps with live delta patching
- `ftl_composer_learn`: Analyze Solana programs via IDL and live transactions
- `ftl_composer_diagnose`: Diagnose failed Solana transactions with repair hints
- `ftl_build_combo_tx`: Build atomic cross-program Solana DeFi combo transaction
- `ftl_swap_atomic`: Quote and build atomic 37-DEX Solana V0 swap via lp-zap
- `ftl_pools_hot`: Scan hot 37-DEX Solana LP pools by velocity and inflow
- `ftl_wallets_top_lps`: Rank top Solana LP whales and live copy-LP zap signals
- `ftl_holdings_xray`: Inspect Solana wallet holdings, LP positions, and unwind
- `ftl_token_safety`: Audit Solana mint risk, extensions, holders, and LP depth
- `ftl_idl_decode`: Decode Solana program IDLs and raw instructions
- `ftl_game_copy_lp`: Rank verifiable Solana copy-LP whales and zaps
- `ftl_game_fee_sniper`: Scan live Solana LP pools by fee-yield and EV bps
- `ftl_game_kelly_lp`: Compute fractional-Kelly Solana LP sizing and zap tx
- `ftl_intercompose_recipes`: List pre-learned Solana fleet and DeFi atomic recipes
- `ftl_search_tools`: Search all FTL and learned Solana MCP tools
- `ftl_invoke_tool`: Invoke any FTL or learned Solana MCP tool by name
- `ftl_list_programs`: List pre-learned fleet and indexed Solana programs
- `ftl_d_pumpswap_buy_via_prog_pfeeux`: Compose Pumpswap buy via prog pfeeux atomic tx
- `ftl_d_prog_raptord5_swap_via_pumpswap_prog_pfeeux`: Compose Prog Raptord5 swap via pumpswap prog pfeeux atomic tx
- `ftl_d_meteora_dbc_migration_damm_v2_via_meteora_damm_v2`: Compose Meteora DBC migration damm v2 via meteora damm v2 tx
- `ftl_d_prog_g7mvcm9y_swap_via_pumpswap_prog_pfeeux`: Compose Prog G7mvcm9y swap via pumpswap prog pfeeux atomic tx
- `ftl_d_prog_provf4pm_swap_tob_enhanced`: Swap Prog Provf4pm swap tob enhanced Solana tx
- `ftl_d_jupiter_v6_shared_accounts_route_v2`: Build Jupiter V6 shared accounts route v2 Solana tx
- `ftl_d_prog_mfv2hwf3_lending_account_borrow`: Build Prog Mfv2hwf3 lending account borrow Solana tx
- `ftl_d_prog_ghosty4z_sweep_fees`: Build Prog Ghosty4z sweep fees Solana tx
- `ftl_d_prog_lyc8yiis_claim_incentives`: Execute Prog Lyc8yiis claim incentives Solana tx
- `ftl_d_meteora_damm_v2_swap2`: Swap Meteora DAMM V2 swap2 Solana tx

## Auth and Safety Rules

- Auth mode: No auth for free discovery, pool scanning, safety audits, and recipe tools; x402 v2 USDC or X-Holosol-Session on paid composer calls.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
