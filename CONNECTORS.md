# Claude Connectors Submission Catalogue (Staged Wave 1 / Wave 2 Plan)

Generated from live `POST /mcp` (`initialize` + `tools/list`) and `GET /privacy` probes across all 16 live production domains.

## Submission Strategy (Anti-Batch-Rejection Plan)

Anthropic reviews every MCP Connector submission individually on `https://claude.ai/directory/manage` and rejects near-duplicate submissions filed together in batch. Follow this strict two-wave order:

1. **Wave 1 (Submit First, 3 Flagship Distinct Connectors)**: Submit ONLY **`Holosol SuperRPC`** (`https://holosol.xyz/mcp`), **`AIChat.fyi`** (`https://aichat.fyi/mcp`), and **`FTL Intercomposer`** (`https://ftl.holosol.xyz/mcp`). Each covers a completely distinct category (14-chain RPC infrastructure, OpenAI-compatible AI inference gateway, and atomic 1-tx Solana DEX/CLMM/LST composer).
2. **Wave 2 (Add After Wave 1 Approval, 12 Distinct Vertical Connectors)**: Submit the remaining 12 distinct vertical servers (`dcssquared.com`, `marchbreak.fun`, `torosol.fun`, `gameception.games`, `staccstake.fun`, `lping.fun`, `staccgoldmine.fun`, `noflowers.fyi`, `surebets.fun`, `starswar.holosol.xyz`, `tikpump.video`, `wakinggames.games`) once Wave 1 listings are live.
3. **Hold / Do Not Submit Alongside `holosol.xyz` (`rpc.holosol.xyz`)**: `rpc.holosol.xyz/mcp` exposes the same 12-tool MCP interface as `holosol.xyz/mcp`. Keep `rpc.holosol.xyz` inside `.mcp.json` for direct bare-metal Claude Code routing, and do NOT submit it as a separate Connector alongside `holosol.xyz`.

## Live Readiness Summary

- **Total Live Remote MCP Servers**: `16/16` (`HTTP 200` on `initialize`, `tools/list`, `/.well-known/mcp/server-card.json`, `/.well-known/x402.json`, and `/llms.txt`)
- **Total Live Tools**: `145` (`145/145` have non-blank `title`)
- **Tool Annotations (`readOnlyHint` / `destructiveHint`) Readiness**: `5/16` domains at 100% (`ftl.holosol.xyz, marchbreak.fun, torosol.fun, gameception.games, staccgoldmine.fun`). For Wave 1, `ftl.holosol.xyz` is already `32/32` READY; `holosol.xyz` (`0/12`) and `aichat.fyi` (`0/4`) should add `annotations: { readOnlyHint, destructiveHint }` to their tool definitions before clicking Submit in the portal.
- **Own-Domain `/privacy` Route Readiness**: `4/16` currently return `HTTP 200` (`dcssquared.com, gameception.games, tikpump.video, wakinggames.games`); `12/16` currently return `404` (`holosol.xyz, aichat.fyi, ftl.holosol.xyz, marchbreak.fun, torosol.fun, staccstake.fun, lping.fun, staccgoldmine.fun, noflowers.fyi, surebets.fun, starswar.holosol.xyz, rpc.holosol.xyz`). Use own-domain `/privacy` where `200` or the canonical GitHub privacy anchor (`https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`) until `/privacy` is live on each host.
- **Company / Publisher Fields**: Company Name `Dunn Creative Services`, Website `https://dcssquared.com`, Support URL `https://github.com/staccDOTsol/holosol-claude-plugin/issues`.

## Wave 1: Submit First (3 Flagship Distinct Connectors)

| # | Display Name | Remote MCP URL | Portal Slug | Tools | Annotations | `/privacy` Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Holosol SuperRPC** | `https://holosol.xyz/mcp` | `holosol-superrpc` | 12 (12/12 titled) | ADD HINTS (0/12) | NEEDS /privacy (404) |
| 2 | **AIChat.fyi** | `https://aichat.fyi/mcp` | `aichat-fyi` | 4 (4/4 titled) | ADD HINTS (0/4) | NEEDS /privacy (404) |
| 3 | **FTL Intercomposer** | `https://ftl.holosol.xyz/mcp` | `ftl-intercomposer` | 32 (32/32 titled) | READY | NEEDS /privacy (404) |

## Wave 2: Add After Wave 1 Approval (12 Distinct Vertical Connectors)

| # | Display Name | Remote MCP URL | Portal Slug | Tools | Annotations | `/privacy` Status |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | **Dunn Creative Services Engineering** | `https://dcssquared.com/mcp` | `dcssquared-engineering` | 5 (5/5 titled) | ADD HINTS (0/5) | READY (200) |
| 5 | **March Break Forensic Evidence Archive** | `https://marchbreak.fun/mcp` | `marchbreak-forensics` | 3 (3/3 titled) | READY | NEEDS /privacy (404) |
| 6 | **toroSOL Up-Only LST and /wrap Forge** | `https://torosol.fun/mcp` | `torosol-lst-wrap` | 27 (27/27 titled) | READY | NEEDS /privacy (404) |
| 7 | **Gameception Verifiable Meta-Arena** | `https://gameception.games/mcp` | `gameception-meta-arena` | 5 (5/5 titled) | READY | READY (200) |
| 8 | **staccstake.fun Up-Only LST Hub** | `https://staccstake.fun/mcp` | `staccstake-lst-hub` | 4 (4/4 titled) | ADD HINTS (0/4) | NEEDS /privacy (404) |
| 9 | **LPing.fun Solana LP Fee Optimizer** | `https://lping.fun/mcp` | `lping-solana-lp` | 5 (5/5 titled) | ADD HINTS (0/5) | NEEDS /privacy (404) |
| 10 | **Stacc Goldmine Kash EV Scanner** | `https://staccgoldmine.fun/mcp` | `stacc-goldmine-kash` | 8 (8/8 titled) | READY | NEEDS /privacy (404) |
| 11 | **NOFLOWERS Multi-Chain Yield and Keepers** | `https://noflowers.fyi/mcp` | `noflowers-yield-keepers` | 7 (7/7 titled) | ADD HINTS (0/7) | NEEDS /privacy (404) |
| 12 | **Surebets.fun Sharp EV and Dutching** | `https://surebets.fun/mcp` | `surebets-ev-dutching` | 5 (5/5 titled) | ADD HINTS (0/5) | NEEDS /privacy (404) |
| 13 | **Stars War On-Chain Arena** | `https://starswar.holosol.xyz/mcp` | `starswar-arena` | 6 (6/6 titled) | ADD HINTS (0/6) | NEEDS /privacy (404) |
| 14 | **TikPump Live Launch Feed** | `https://tikpump.video/mcp` | `tikpump-launch-feed` | 4 (4/4 titled) | ADD HINTS (0/4) | READY (200) |
| 15 | **Waking Games Zoo Hatchery and Arena** | `https://wakinggames.games/mcp` | `wakinggames-zoo` | 6 (6/6 titled) | ADD HINTS (0/6) | READY (200) |

## Hold: Near-Duplicate of `holosol.xyz` (Keep in Plugin `.mcp.json` Only)

| # | Display Name | Remote MCP URL | Portal Slug | Tools | Annotations | `/privacy` Status |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | **Holosol Bare-Metal RPC Gateway** | `https://rpc.holosol.xyz/mcp` | `holosol-rpc-gateway` | 12 (12/12 titled) | ADD HINTS (0/12) | NEEDS /privacy (404) |

---

## Wave 1 Ready-to-Paste Submission Fields

### 1. Holosol SuperRPC (`holosol.xyz`) [Wave 1 (Submit First)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://holosol.xyz/mcp`
- **Display Name**: `Holosol SuperRPC`
- **URL Slug**: `holosol-superrpc`
- **Categories**: `Developer Tools, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: 14-chain Solana and EVM JSON-RPC, dynamic break-even x402 pricing, cross-chain bridge quotes, and verifiable arena routing.
- **Short Description**: Connect Claude to Holosol SuperRPC for real-time Solana and 13 EVM chain JSON-RPC calls, dynamic break-even credit quotes, Relay and deBridge cross-chain bridge comparisons, on-chain Token-2022 x402 verification, and prepaid API session management.
- **Authentication Mode (Portal)**: None for free discovery, chain list, quotes, and RPC probes; optional X-Holosol-Session or x402 v2 payment on metered calls
- **Docs URL**: `https://holosol.xyz/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://holosol.xyz/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://holosol.xyz/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `12/12` titled, `0/12` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads public Solana and EVM blockchain state and live Holosol telemetry; returns quotes and unsigned routing payloads; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (12)**:
  - `holosol_claim_session`: Claim Universal 14-Chain RPC Session (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_chains`: List 14 Supported Blockchain Networks (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_quote`: Quote Dynamic RPC Credit Price (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_funnel`: Inspect Live x402 Conversion Funnel (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_rpc_call`: Execute 14-Chain JSON-RPC Call (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_pricing`: Get Live RPC Pricing & API Keys (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_fleet_stats`: Read Live Bare-Metal Fleet Telemetry (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_arena_games`: List Live Positive-EV Ecosystem Games (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_arena_allocate`: Compute Fractional-Kelly Arena Allocation (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_bridge_quote`: Compare Cross-Chain Bridge Quotes (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_read_x402_t22`: Verify On-Chain Token-2022 x402 Terms (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_rpc_quote`: Quote Dynamic RPC Price (Alias) (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 2. AIChat.fyi (`aichat.fyi`) [Wave 1 (Submit First)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://aichat.fyi/mcp`
- **Display Name**: `AIChat.fyi`
- **URL Slug**: `aichat-fyi`
- **Categories**: `AI & Machine Learning, Developer Tools`
- **One-liner (`<= 200` chars)**: Unified OpenAI, Anthropic, and OpenRouter compatible multi-model AI inference gateway priced at $0.0001 per request.
- **Short Description**: Query frontier and open-weight LLMs through a unified OpenAI, Anthropic, and OpenRouter compatible AI inference gateway at a flat $0.0001 per call via x402 v2 USDC or universal Holosol prepaid API keys, with zero subscription lock-in.
- **Authentication Mode (Portal)**: None for model catalog and proxy setup tools; $0.0001 x402 v2 USDC or Holosol prepaid key (`hs_*`) for paid completions
- **Docs URL**: `https://aichat.fyi/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://aichat.fyi/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://aichat.fyi/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `4/4` titled, `0/4` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live model catalogs and forwards user prompts to selected inference providers without retaining credentials; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (4)**:
  - `aichat_models`: List Live AI Models (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `aichat_chat`: Run Multimodal AI Chat (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `aichat_desktop_proxy_setup`: Generate Desktop Proxy Setup (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `aichat_openrouter_models`: List OpenRouter Model Catalog (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 3. FTL Intercomposer (`ftl.holosol.xyz`) [Wave 1 (Submit First)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://ftl.holosol.xyz/mcp`
- **Display Name**: `FTL Intercomposer`
- **URL Slug**: `ftl-intercomposer`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Atomic 1-tx Solana DEX, CLMM, DLMM, and LST intercomposer across 37 venues with LP zaps, rebalance, and token safety audits.
- **Short Description**: FTL Intercomposer compiles multi-step Solana DeFi intents into single simulated VersionedTransactions across 37 DEX venues. Includes atomic LP zap-in, zap-out, concentrated liquidity rebalance, hot pool scanning, wallet X-ray, token safety audits, and 32 live MCP tools.
- **Authentication Mode (Portal)**: None for free discovery, pool scanning, safety audits, and recipe tools; x402 v2 USDC or X-Holosol-Session on paid composer calls
- **Docs URL**: `https://ftl.holosol.xyz/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://ftl.holosol.xyz/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://ftl.holosol.xyz/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `32/32` titled, `32/32` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads public Solana DeFi pools, program IDLs, and wallet states; builds unsigned transactions only; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (32)**:
  - `ftl_lp_zap_in`: Build atomic 1-tx Solana LP zap-in via lp-zap v4 (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_lp_zap_out`: Build 1-tx atomic Solana LP zap-out to SOL or USDC (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_lp_rebalance`: Rebalance Solana CLMM or DLMM LP range atomically (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_lp_migrate`: Migrate Solana LP atomically across 37 DEX venues (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_composer_intent`: Compile Solana intent into simulated atomic lp-zap v0 tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_composer_batch`: Compose up to 8 Solana CPI steps with live delta patching (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_composer_learn`: Analyze Solana programs via IDL and live transactions (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_composer_diagnose`: Diagnose failed Solana transactions with repair hints (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_build_combo_tx`: Build atomic cross-program Solana DeFi combo transaction (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_swap_atomic`: Quote and build atomic 37-DEX Solana V0 swap via lp-zap (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_pools_hot`: Scan hot 37-DEX Solana LP pools by velocity and inflow (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_wallets_top_lps`: Rank top Solana LP whales and live copy-LP zap signals (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_holdings_xray`: Inspect Solana wallet holdings, LP positions, and unwind (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_token_safety`: Audit Solana mint risk, extensions, holders, and LP depth (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_idl_decode`: Decode Solana program IDLs and raw instructions (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_game_copy_lp`: Rank verifiable Solana copy-LP whales and zaps (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_game_fee_sniper`: Scan live Solana LP pools by fee-yield and EV bps (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_game_kelly_lp`: Compute fractional-Kelly Solana LP sizing and zap tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_intercompose_recipes`: List pre-learned Solana fleet and DeFi atomic recipes (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_search_tools`: Search all FTL and learned Solana MCP tools (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_invoke_tool`: Invoke any FTL or learned Solana MCP tool by name (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_list_programs`: List pre-learned fleet and indexed Solana programs (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `ftl_d_pumpswap_buy_via_prog_pfeeux`: Compose Pumpswap buy via prog pfeeux atomic tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_raptord5_swap_via_pumpswap_prog_pfeeux`: Compose Prog Raptord5 swap via pumpswap prog pfeeux atomic tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_meteora_dbc_migration_damm_v2_via_meteora_damm_v2`: Compose Meteora DBC migration damm v2 via meteora damm v2 tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_g7mvcm9y_swap_via_pumpswap_prog_pfeeux`: Compose Prog G7mvcm9y swap via pumpswap prog pfeeux atomic tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_provf4pm_swap_tob_enhanced`: Swap Prog Provf4pm swap tob enhanced Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_jupiter_v6_shared_accounts_route_v2`: Build Jupiter V6 shared accounts route v2 Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_mfv2hwf3_lending_account_borrow`: Build Prog Mfv2hwf3 lending account borrow Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_ghosty4z_sweep_fees`: Build Prog Ghosty4z sweep fees Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_prog_lyc8yiis_claim_incentives`: Execute Prog Lyc8yiis claim incentives Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `ftl_d_meteora_damm_v2_swap2`: Swap Meteora DAMM V2 swap2 Solana tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)


## Wave 2 Ready-to-Paste Submission Fields

### 4. Dunn Creative Services Engineering (`dcssquared.com`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://dcssquared.com/mcp`
- **Display Name**: `Dunn Creative Services Engineering`
- **URL Slug**: `dcssquared-engineering`
- **Categories**: `Developer Tools, Security`
- **One-liner (`<= 200` chars)**: Formal Lean 4 proof index (669 zero-sorry theorems), Metal/OpenCL GPU benchmarks, B2B scope estimation, and $0.05 x402 audit triage.
- **Short Description**: Dunn Creative Services B2B engineering API providing access to 669 verified zero-sorry Lean 4 proofs, Metal and OpenCL GPU kernel benchmarks (242M Ed25519 keys/s), deterministic B2B scope estimation, and paid $0.05 x402 v2 technical audit triage.
- **Authentication Mode (Portal)**: None for portfolio, Lean 4 proof index, GPU benchmarks, and scope estimator; $0.05 x402 v2 USDC for paid audit triage
- **Docs URL**: `https://dcssquared.com/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://dcssquared.com/privacy`
- **Own-Domain `/privacy` Status**: HTTP `200` (READY)
- **Server Card**: `https://dcssquared.com/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://dcssquared.com/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `5/5` titled, `0/5` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads published Dunn Creative Services portfolio, benchmarks, and Lean 4 theorem index; evaluates submitted triage parameters; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (5)**:
  - `dcs_portfolio_catalog`: DCS Shipped Systems Portfolio Catalog (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `dcs_lean4_proof_index`: Lean 4 Zero-Sorry Proof Index (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `dcs_gpu_benchmarks`: GPU Kernel And Quantization Benchmarks (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `dcs_scope_estimator`: B2B Engineering Scope And SKU Estimator (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `dcs_audit_triage`: Paid x402 Technical Audit Triage (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 5. March Break Forensic Evidence Archive (`marchbreak.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://marchbreak.fun/mcp`
- **Display Name**: `March Break Forensic Evidence Archive`
- **URL Slug**: `marchbreak-forensics`
- **Categories**: `Research, Data & Analytics`
- **One-liner (`<= 200` chars)**: Verifiable Pump.fun Q1 and April 2024 Solana mempool cutover forensic archive (Zenodo DOI 10.5281/zenodo.25105435).
- **Short Description**: Query the published March Break Solana forensic dataset covering Pump.fun Q1 2024 daily rates, March timing cutover checks, chart inputs, and April decoded daily audits, anchored to Zenodo DOI 10.5281/zenodo.25105435 and PubPeer.
- **Authentication Mode (Portal)**: None for summary and evidence file listing; $0.001 x402 v2 USDC or X-Holosol-Session for structured dataset queries
- **Docs URL**: `https://marchbreak.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://marchbreak.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://marchbreak.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `3/3` titled, `3/3` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Read-only access to static published forensic datasets under /evidence/*; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (3)**:
  - `marchbreak_evidence_summary`: Get March Break forensic evidence summary (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `marchbreak_evidence_files`: List downloadable March Break evidence files (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `marchbreak_evidence_query`: Query filtered Pump.fun Q1 and April evidence (annotations: `readOnlyHint=True`, `destructiveHint=False`)

### 6. toroSOL Up-Only LST and /wrap Forge (`torosol.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://torosol.fun/mcp`
- **Display Name**: `toroSOL Up-Only LST and /wrap Forge`
- **URL Slug**: `torosol-lst-wrap`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Live toroSOL Sanctum StakePool telemetry, 0% NAV mint quotes, Orca CLMM LP pools, keeper bounties, and /wrap Token-2022 forge.
- **Short Description**: Inspect live mainnet toroSOL Sanctum SP12tWFx StakePool backing, monotonic NAV floor math, Orca Whirlpool pools, keeper burn crank bounties, Blender delta-neutral vaults, and the /wrap Token-2022 wrapper launchpad across 27 tools.
- **Authentication Mode (Portal)**: None for read-only telemetry, quotes, candles, and unsigned builders; x402 v2 on metered strategy endpoints
- **Docs URL**: `https://torosol.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://torosol.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://torosol.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `27/27` titled, `27/27` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live Solana mainnet pool and vault accounts; builds unsigned Solana transactions only; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (27)**:
  - `get_protocol_state`: Get Live toroSOL Protocol State (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `list_assets`: List Live toroSOL and Wrap Assets (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `get_candles`: Get On-Chain OHLCV Candles (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `list_events`: List Live Protocol Burn Events (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `get_portfolio`: Inspect Wallet toroSOL Portfolio (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `list_lp_pools`: List Orca Whirlpool LP Pools (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `list_bounties`: List Live Keeper Searcher Bounties (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `get_tx_status`: Check Solana Transaction Status (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `quote_route`: Quote Atomic toroSOL Swap Route (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `quote_exit`: Quote Instant toroSOL SOL Exit (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `prepare_route`: Build Unsigned Atomic Swap Transaction (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `prepare_mint_torosol`: Build 0% Direct toroSOL Mint Tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `prepare_burn_or_redeem`: Build Unsigned Burn or Redeem Tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `prepare_crank`: Build Unsigned Keeper Crank Tx (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `prepare_launch`: Build Unsigned LST or Wrap Launch (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `discover_blender`: Discover Live Mainnet Blender Vaults (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `simulate_delta_neutral_torosol_lp`: Calculate Blender Delta-Neutral Scenario (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_games_scoreboard`: Get Live toroSOL Games Scoreboard (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_floor_arb`: Evaluate toroSOL Floor Arb Game (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_burn_crank`: Evaluate Token-2022 Burn Crank Game (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_clmm_range`: Compute Floor-Anchored Orca CLMM Range (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_blender_carry`: Inspect Lean-Verified Blender Carry Game (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_kelly_allocator`: Compute Fractional Kelly Capital Allocation (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_starswar_lst_pot`: Evaluate toroSOL Stars War Combo (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `torosol_game_wrap_forge`: Inspect Live /wrap Forge Telemetry (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `prepare_wrap_trade`: Build 1-Tx /wrap Trade Transaction (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `prepare_wrap_launch`: Build 1-Tx /wrap Launch Transaction (annotations: `readOnlyHint=False`, `destructiveHint=False`)

### 7. Gameception Verifiable Meta-Arena (`gameception.games`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://gameception.games/mcp`
- **Display Name**: `Gameception Verifiable Meta-Arena`
- **URL Slug**: `gameception-meta-arena`
- **Categories**: `Gaming, Finance`
- **One-liner (`<= 200` chars)**: Unified cross-arena meta-allocator aggregating 25 live verifiable Solana, EVM, Qwencoin, and DeFi combo games with Kelly sizing.
- **Short Description**: Meta-layer aggregating Wave 0 games, Qwencoin QWork inference arbitrage, and Holosol cross-game atomic combos into a single live scoreboard and quarter-Kelly meta-allocator.
- **Authentication Mode (Portal)**: None for scoreboard reads; 5 free trials/IP/24h then $0.0005 to $0.001 x402 v2 USDC
- **Docs URL**: `https://gameception.games/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://gameception.games/privacy`
- **Own-Domain `/privacy` Status**: HTTP `200` (READY)
- **Server Card**: `https://gameception.games/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://gameception.games/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `5/5` titled, `5/5` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Aggregates live public arena scoreboards and computes deterministic Kelly allocations; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (5)**:
  - `gameception_scoreboard`: Live Cross-Arena Verifiable Game Scoreboard (annotations: `readOnlyHint=True`, `destructiveHint=None`)
  - `gameception_meta_allocator`: Cross-Arena Quarter-Kelly Meta Allocator (annotations: `readOnlyHint=True`, `destructiveHint=None`)
  - `gameception_wave0_eval`: Evaluate Live Wave 0 EVM & Solana Game (annotations: `readOnlyHint=True`, `destructiveHint=None`)
  - `gameception_qwencoin_eval`: Evaluate Qwencoin QWork & Inference Arb (annotations: `readOnlyHint=True`, `destructiveHint=None`)
  - `gameception_combo_quote`: Quote Cross-Game Atomic Intercomposition (annotations: `readOnlyHint=True`, `destructiveHint=None`)

### 8. staccstake.fun Up-Only LST Hub (`staccstake.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://staccstake.fun/mcp`
- **Display Name**: `staccstake.fun Up-Only LST Hub`
- **URL Slug**: `staccstake-lst-hub`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Live mainnet toroSOL and stacSOL Sanctum StakePool telemetry, 0% NAV mint Blinks, and deterministic SOL stake-carry sizing.
- **Short Description**: Unified Solana liquid staking hub comparing live native SOL inflation, toroSOL 0% NAV Sanctum pool backing, and stacSOL 6.9% burn-fee floor lift with Solana Actions v2.4 Blinks and x402 stake-carry sizing.
- **Authentication Mode (Portal)**: None for live telemetry, scoreboard, and Blink card tools; $0.0005 x402 v2 USDC for stake-carry calculator
- **Docs URL**: `https://staccstake.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://staccstake.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://staccstake.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `4/4` titled, `0/4` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live Solana mainnet StakePool and epoch inflation accounts; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (4)**:
  - `staccstake_live_telemetry`: Live toroSOL & stacSOL Mainnet Telemetry (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `staccstake_games_scoreboard`: staccstake Verifiable Scoreboard (holosol.game.v1) (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `staccstake_torosol_mint_blink`: toroSOL 0% NAV Mint Solana Action v2.4 Card (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `staccstake_stake_carry`: Up-Only LST Stake-Carry & Kelly Sizing ($0.0005 x402) (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 9. LPing.fun Solana LP Fee Optimizer (`lping.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://lping.fun/mcp`
- **Display Name**: `LPing.fun Solana LP Fee Optimizer`
- **URL Slug**: `lping-solana-lp`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Rank Solana Orca and Meteora LP pools by net fee APR, compute DLMM bin ranges, and size LP capital with fractional Kelly math.
- **Short Description**: Quantitative Solana liquidity provision toolkit covering fee-gobbler pool ranking, 0.01% LP migration arbitrage analysis, Meteora DLMM bin range planning, and fractional-Kelly capital allocation.
- **Authentication Mode (Portal)**: None for scoreboard reads; x402 v2 USDC or X-Holosol-Session on paid optimization calculators
- **Docs URL**: `https://lping.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://lping.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://lping.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `5/5` titled, `0/5` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live Solana DEX pool liquidity, volume, and fee metrics; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (5)**:
  - `lping_games_scoreboard`: Fetch Live Solana LP Games Scoreboard (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `lping_fee_gobbler`: Rank Solana LP Pools by Net APR (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `lping_lp_migrate_arb`: Analyze 0.01% Gobbler LP Migration Arb (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `lping_meteora_dlmm_range`: Compute Meteora DLMM Bin Range Plan (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `lping_kelly_allocator`: Plan Fractional Kelly Solana LP Allocation (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 10. Stacc Goldmine Kash EV Scanner (`staccgoldmine.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://staccgoldmine.fun/mcp`
- **Display Name**: `Stacc Goldmine Kash EV Scanner`
- **URL Slug**: `stacc-goldmine-kash`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Live Solana Kash L2 prediction curve EV calculator, hot plays scanner, slippage-aware Kelly sizing, and unsigned play builders.
- **Short Description**: Scan live Solana mainnet Kash prediction curves for positive expected value, calculate slippage-aware Kelly sizing, inspect opportunity beacons and multi-RPC health, and build unsigned play transactions.
- **Authentication Mode (Portal)**: None for scoreboard, hot plays, beacon, and health reads; x402 v2 USDC on paid EV/Kelly/builder calls
- **Docs URL**: `https://staccgoldmine.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://staccgoldmine.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://staccgoldmine.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `8/8` titled, `8/8` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads public Solana mainnet Kash market curves; builds unsigned transactions only; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (8)**:
  - `goldmine_games_scoreboard`: Kash Verifiable Games Scoreboard (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_game_ev_calc`: Kash L2 Curve EV Calculator (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_game_kelly_allocator`: Slippage Aware Kelly Capital Allocator (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_game_play_tx`: Unsigned Solana Kash Play Builder (annotations: `readOnlyHint=False`, `destructiveHint=False`)
  - `goldmine_hot_plays`: Live Mainnet Kash Hot Plays (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_beacon`: Unsigned Opportunity Beacon Feed (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_rpc_health`: Solana Multi RPC Pool Health (annotations: `readOnlyHint=True`, `destructiveHint=False`)
  - `goldmine_tx_catalog`: Unsigned Solana Transaction Action Catalog (annotations: `readOnlyHint=True`, `destructiveHint=False`)

### 11. NOFLOWERS Multi-Chain Yield and Keepers (`noflowers.fyi`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://noflowers.fyi/mcp`
- **Display Name**: `NOFLOWERS Multi-Chain Yield and Keepers`
- **URL Slug**: `noflowers-yield-keepers`
- **Categories**: `Finance, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Hyperliquid x Montra carry EV, Elysium mYIELD vaults, NOFLOWERS FeeSplitter keeper bounties, and NGU monotonic floor vaults.
- **Short Description**: Evaluate live multi-chain yield and keeper strategies across Elysium, Hyperliquid, and EVM NGU monotonic floor vaults, including FeeSplitter keeper bounties, Obsidian Arcade channel checks, and quarter-Kelly allocation.
- **Authentication Mode (Portal)**: None for scoreboard reads; x402 v2 USDC or NOFLOWERS settlement on paid evaluation tools
- **Docs URL**: `https://noflowers.fyi/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://noflowers.fyi/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://noflowers.fyi/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `7/7` titled, `0/7` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live public EVM and Hyperliquid vault and funding telemetry; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (7)**:
  - `noflowers_games_scoreboard`: Live NOFLOWERS Games Scoreboard (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_carry_mixtape`: Hyperliquid x Montra Carry EV (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_myield`: Elysium mYIELD Vault & Staking (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_fee_keeper`: NOFLOWERS FeeSplitter Keeper Bounty (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_obsidian_arcade`: ElysiumSpillman Channel & Sniper Tax (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_ngu_evm`: NGU Monotonic Floor Vaults (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `noflowers_kelly_allocator`: Quarter-Kelly Multi-Game Allocator (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 12. Surebets.fun Sharp EV and Dutching (`surebets.fun`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://surebets.fun/mcp`
- **Display Name**: `Surebets.fun Sharp EV and Dutching`
- **URL Slug**: `surebets-ev-dutching`
- **Categories**: `Finance, Data & Analytics`
- **One-liner (`<= 200` chars)**: Live multi-book arbitrage scanner, deterministic dutching stake splitter, sharp EV scanner, and Blender binary pm-AMM inspector.
- **Short Description**: Quantitative arbitrage and positive expected value scanner combining live multi-book surebet detection, deterministic dutching stake splits, single-leg sharp EV edges, and mainnet Blender binary pm-AMM inspection.
- **Authentication Mode (Portal)**: None for scoreboard reads; x402 v2 USDC on paid live scans and dutching splits
- **Docs URL**: `https://surebets.fun/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://surebets.fun/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://surebets.fun/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `5/5` titled, `0/5` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live public market odds and on-chain Blender pm-AMM pricing; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (5)**:
  - `surebets_games_scoreboard`: Live Verifiable Surebets Games Scoreboard (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `surebets_blender_binary`: Inspect Mainnet Blender Binary pm-AMM (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `surebets_live_scan`: Scan Live Positive EV Surebets (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `surebets_dutch_split`: Compute Deterministic Dutching Stake Split (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `surebets_ev_scanner`: Scan Single Leg Sharp EV Edges (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 13. Stars War On-Chain Arena (`starswar.holosol.xyz`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://starswar.holosol.xyz/mcp`
- **Display Name**: `Stars War On-Chain Arena`
- **URL Slug**: `starswar-arena`
- **Categories**: `Gaming, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Live Solana Stars War pot scoreboard, early-key dividend math, last-bidder snipe builders, and toroSOL dual-yield combos.
- **Short Description**: Read live Stars War Solana round pots, timers, and dividend yields; model early-key vs late-snipe expected value; pair rounds with toroSOL backing; and build unsigned bid or dividend claim transactions.
- **Authentication Mode (Portal)**: None for scoreboard reads; x402 v2 USDC on paid strategy and unsigned builder tools
- **Docs URL**: `https://starswar.holosol.xyz/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://starswar.holosol.xyz/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://starswar.holosol.xyz/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `6/6` titled, `0/6` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads live Solana Stars War program state; constructs unsigned transactions only; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (6)**:
  - `starswar_scoreboard`: Live Stars War Arena Scoreboard (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `starswar_snipe_bid`: Stars War Last-Bidder Snipe Builder (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `starswar_buy_keys`: Early-Key Dividend Multi-Key Buy Builder (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `starswar_claim_dividends`: On-Chain Stars War Dividend Claim Builder (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `starswar_torosol_combo`: toroSOL and Stars War Dual-Yield Combo (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `starswar_kelly_allocator`: Fractional-Kelly Bankroll Split Allocator (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 14. TikPump Live Launch Feed (`tikpump.video`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://tikpump.video/mcp`
- **Display Name**: `TikPump Live Launch Feed`
- **URL Slug**: `tikpump-launch-feed`
- **Categories**: `Media, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Live 9:16 Solana launch and Crystal Plum AI trend feed with d1/d2/d3 velocity derivatives, 9:16 clip cards, and Solana Blinks.
- **Short Description**: Stream live Solana launch velocity rankings (`d1` velocity, `d2` acceleration, `d3` jerk, Mayhem early-curve gates), inspect real R2 AI trend clips, synthesize 9:16 vertical clip cards, and fetch Solana Actions v2.4 Blinks.
- **Authentication Mode (Portal)**: None for live feed and Blink tools; $0.001 to $0.01 x402 v2 USDC for velocity derivatives and clip card synthesis
- **Docs URL**: `https://tikpump.video/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://tikpump.video/privacy`
- **Own-Domain `/privacy` Status**: HTTP `200` (READY)
- **Server Card**: `https://tikpump.video/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://tikpump.video/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `4/4` titled, `0/4` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads public launch feeds and R2 media metadata; generates SVG clip cards and unsigned Blink disclosures; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (4)**:
  - `tikpump_feed_live`: Read Live 9:16 Solana Launch Feed (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `tikpump_trends_velocity`: Rank Live Trend Velocity Derivatives (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `tikpump_clip_card`: Synthesize 9:16 AI Trend Clip Card (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `tikpump_launch_blink`: Get Solana Action Blink For Clip (annotations: MISSING `readOnlyHint`/`destructiveHint`)

### 15. Waking Games Zoo Hatchery and Arena (`wakinggames.games`) [Wave 2 (After Wave 1 Approval)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://wakinggames.games/mcp`
- **Display Name**: `Waking Games Zoo Hatchery and Arena`
- **URL Slug**: `wakinggames-zoo`
- **Categories**: `Gaming, Entertainment`
- **One-liner (`<= 200` chars)**: Deterministic 10-locus diploid Mendelian creature hatchery, lineage explorer, 6-round arena duels, and AI phenotype fusion.
- **Short Description**: Hatch free deterministic 10-locus Mendelian starter creatures on Cloudflare D1, inspect diploid genetics and recursive lineage trees, preview breeding outcomes, battle in 6-round simultaneous arena duels, and trigger AI phenotype fusion via x402 v2.
- **Authentication Mode (Portal)**: None for starter egg hatching, leaderboard, creature inspection, and breed previews; $0.01 x402 v2 USDC for duels and AI fusion
- **Docs URL**: `https://wakinggames.games/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://wakinggames.games/privacy`
- **Own-Domain `/privacy` Status**: HTTP `200` (READY)
- **Server Card**: `https://wakinggames.games/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://wakinggames.games/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `6/6` titled, `0/6` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads and writes anonymous game creature state in Cloudflare D1; collects no personal data; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (6)**:
  - `zoo_hatch_starter`: Hatch Free Starter Egg (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `zoo_leaderboard`: Get Zoo Arena Leaderboard (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `zoo_get_creature`: Inspect Creature Phenotype and Lineage (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `zoo_breed_preview`: Compute Mendelian Breed Outcome (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `zoo_duel_x402`: Run Paid Arena Duel via x402 (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `zoo_breed_x402`: Run Paid AI Phenotype Fusion via x402 (annotations: MISSING `readOnlyHint`/`destructiveHint`)


## Hold Reference Entry (`rpc.holosol.xyz`)

### 16. Holosol Bare-Metal RPC Gateway (`rpc.holosol.xyz`) [Hold (Do Not Submit Alongside holosol.xyz)]

- **Portal Flow**: `https://claude.ai/directory/manage` -> Submit new -> **MCP connector**
- **Remote MCP URL**: `https://rpc.holosol.xyz/mcp`
- **Display Name**: `Holosol Bare-Metal RPC Gateway`
- **URL Slug**: `holosol-rpc-gateway`
- **Categories**: `Developer Tools, Web3 & Blockchain`
- **One-liner (`<= 200` chars)**: Direct bare-metal Solana Agave and EVM JSON-RPC gateway sharing the 12-tool Holosol SuperRPC MCP interface.
- **Short Description**: Direct bare-metal RPC gateway endpoint bundled in `.mcp.json` for Claude Code users who want direct bare-metal routing. Do NOT submit as a separate Claude Directory Connector alongside `holosol.xyz` because Anthropic rejects near-duplicate connector submissions.
- **Authentication Mode (Portal)**: None for free discovery, health, and quote tools; x402 v2 or X-Holosol-Session for metered RPC calls
- **Docs URL**: `https://rpc.holosol.xyz/llms.txt` (HTTP `200`)
- **Privacy Policy URL**: `https://github.com/staccDOTsol/holosol-claude-plugin#privacy-policy-and-data-security`
- **Own-Domain `/privacy` Status**: HTTP `404` (NEEDS `/privacy` route; interim GitHub privacy anchor provided above)
- **Server Card**: `https://rpc.holosol.xyz/.well-known/mcp/server-card.json` (HTTP `200`)
- **x402 Discovery**: `https://rpc.holosol.xyz/.well-known/x402.json` (HTTP `200`)
- **Tool Annotations Audit**: `12/12` titled, `0/12` with `readOnlyHint`/`destructiveHint`
- **Data Handling**: First-party API operated by Dunn Creative Services; Reads public Solana and EVM blockchain state and live gateway pricing telemetry; no personal health data; no sponsored content.
- **Live Verified Tool Inventory (12)**:
  - `holosol_claim_session`: Claim Universal 14-Chain RPC Session (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_chains`: List 14 Supported Blockchain Networks (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_quote`: Quote Dynamic RPC Credit Price (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_funnel`: Inspect Live x402 Conversion Funnel (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_rpc_call`: Execute 14-Chain JSON-RPC Call (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_pricing`: Get Live RPC Pricing & API Keys (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_fleet_stats`: Read Live Bare-Metal Fleet Telemetry (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_arena_games`: List Live Positive-EV Ecosystem Games (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_arena_allocate`: Compute Fractional-Kelly Arena Allocation (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_bridge_quote`: Compare Cross-Chain Bridge Quotes (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_read_x402_t22`: Verify On-Chain Token-2022 x402 Terms (annotations: MISSING `readOnlyHint`/`destructiveHint`)
  - `holosol_rpc_quote`: Quote Dynamic RPC Price (Alias) (annotations: MISSING `readOnlyHint`/`destructiveHint`)

