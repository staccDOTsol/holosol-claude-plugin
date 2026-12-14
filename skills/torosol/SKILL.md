---
name: torosol
description: Use when the user asks about toroSOL NAV, 0% direct mint or instant exit quotes, Token-2022 burn cranks, Orca CLMM floor-anchored LP ranges, Blender vaults, or launching and trading on torosol.fun/wrap.
---

# toroSOL Up-Only LST & /wrap Forge (`torosol.fun`)

Remote MCP server: `https://torosol.fun/mcp`
Discovery and docs: `https://torosol.fun/llms.txt` and `https://torosol.fun/.well-known/x402.json`

## Workflow

1. Call `get_protocol_state` and `list_assets` to verify live toroSOL NAV floor, backing SOL, and active `/wrap` assets.
2. Call `quote_route` or `quote_exit` before calling `prepare_mint_torosol`, `prepare_route`, or `prepare_wrap_trade`.
3. Call `torosol_games_scoreboard` and `torosol_game_kelly_allocator` to evaluate floor arb, burn crank, CLMM range, and Blender carry expected value.
4. Present exact fee, slippage, and destination disclosures alongside every unsigned transaction.

## Live MCP Tools (27)

- `get_protocol_state`: Get Live toroSOL Protocol State
- `list_assets`: List Live toroSOL and Wrap Assets
- `get_candles`: Get On-Chain OHLCV Candles
- `list_events`: List Live Protocol Burn Events
- `get_portfolio`: Inspect Wallet toroSOL Portfolio
- `list_lp_pools`: List Orca Whirlpool LP Pools
- `list_bounties`: List Live Keeper Searcher Bounties
- `get_tx_status`: Check Solana Transaction Status
- `quote_route`: Quote Atomic toroSOL Swap Route
- `quote_exit`: Quote Instant toroSOL SOL Exit
- `prepare_route`: Build Unsigned Atomic Swap Transaction
- `prepare_mint_torosol`: Build 0% Direct toroSOL Mint Tx
- `prepare_burn_or_redeem`: Build Unsigned Burn or Redeem Tx
- `prepare_crank`: Build Unsigned Keeper Crank Tx
- `prepare_launch`: Build Unsigned LST or Wrap Launch
- `discover_blender`: Discover Live Mainnet Blender Vaults
- `simulate_delta_neutral_torosol_lp`: Calculate Blender Delta-Neutral Scenario
- `torosol_games_scoreboard`: Get Live toroSOL Games Scoreboard
- `torosol_game_floor_arb`: Evaluate toroSOL Floor Arb Game
- `torosol_game_burn_crank`: Evaluate Token-2022 Burn Crank Game
- `torosol_game_clmm_range`: Compute Floor-Anchored Orca CLMM Range
- `torosol_game_blender_carry`: Inspect Lean-Verified Blender Carry Game
- `torosol_game_kelly_allocator`: Compute Fractional Kelly Capital Allocation
- `torosol_starswar_lst_pot`: Evaluate toroSOL Stars War Combo
- `torosol_game_wrap_forge`: Inspect Live /wrap Forge Telemetry
- `prepare_wrap_trade`: Build 1-Tx /wrap Trade Transaction
- `prepare_wrap_launch`: Build 1-Tx /wrap Launch Transaction

## Auth and Safety Rules

- Auth mode: No auth for read-only telemetry, quotes, candles, and unsigned transaction builders; x402 v2 on metered strategy endpoints.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
