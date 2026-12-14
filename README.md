# Holosol SuperRPC and Web3 Agent Suite (Claude Plugin)

Connect Claude in claude.ai chat, Cowork, and Claude Code to all 16 live Holosol, FTL Solana DeFi Composer, AIChat.fyi, toroSOL, Dunn Creative Services, March Break forensic archive, TikPump, and Waking Games Zoo remote MCP servers (145 verified live tools total).

Every server uses standard HTTPS Streamable HTTP MCP transport (`2026-07-28`, `2025-11-25`, `2025-06-18`, and `2025-03-26`), requires zero local binaries or package installs, and never asks for or touches user private keys. Free discovery, telemetry, proof indexes, and quotes work immediately without sign-in; metered endpoints support standard x402 v2 USDC settlement, universal Holosol prepaid session tokens (`https://holosol.xyz/pricing`), or Machine Payments Protocol (`POST https://holosol.xyz/api/mpp/pack`).

## Quick Start

Install directly in Claude Code via the built-in marketplace manifest:

```bash
claude plugin marketplace add staccDOTsol/holosol-claude-plugin
claude plugin install holosol-suite@holosol-marketplace
```

Or test locally in Claude Code from a clone of this repository:

```bash
claude --plugin-dir ./holosol-claude-plugin
```

Validate strict manifest and component compliance:

```bash
claude plugin validate --strict ./holosol-claude-plugin
```

On claude.ai and Cowork, install the plugin from the Claude directory (or upload a zip of this repository under **Add > Upload plugin**), then enable any of the 16 bundled remote MCP connectors under **Connectors** on the plugin detail page.

## Included 16 Remote MCP Servers (145 Live Tools)

| Server Key | Display Name | Remote MCP Endpoint | Tools | Summary |
| --- | --- | --- | --- | --- |
| `holosol` | Holosol 14-Chain SuperRPC | `https://holosol.xyz/mcp` | 12 | 14-chain Solana and EVM JSON-RPC, dynamic break-even x402 pricing, cross-chain bridge quotes, and verifiable arena routing. |
| `holosol-rpc` | Holosol Bare-Metal RPC Gateway | `https://rpc.holosol.xyz/mcp` | 12 | Direct bare-metal Solana Agave and EVM JSON-RPC gateway with OpenRPC 1.4.1 discovery, x402 v2 settlement, and gRPC reflection. |
| `ftl-composer` | FTL Solana DeFi Composer | `https://ftl.holosol.xyz/mcp` | 32 | Atomic 1-tx Solana DeFi composer across 37 DEX venues with LP zaps, CLMM/DLMM rebalance, whale copy-LP, and token safety audits. |
| `aichat-fyi` | AIChat.fyi Multi-Model Gateway | `https://aichat.fyi/mcp` | 4 | Unified OpenAI, Anthropic, and OpenRouter compatible multi-model AI gateway priced at $0.0001 per request via x402 or prepaid keys. |
| `torosol` | toroSOL Up-Only LST & /wrap Forge | `https://torosol.fun/mcp` | 27 | Live toroSOL Sanctum StakePool telemetry, 0% NAV mint quotes, Orca CLMM LP pools, keeper bounties, and /wrap Token-2022 forge. |
| `lping` | LPing.fun Solana LP Fee Optimizer | `https://lping.fun/mcp` | 5 | Rank Solana Orca and Meteora LP pools by net fee APR, compute DLMM bin ranges, and size LP capital with fractional Kelly math. |
| `staccgoldmine` | Stacc Goldmine Kash EV Scanner | `https://staccgoldmine.fun/mcp` | 8 | Live Solana Kash L2 prediction curve EV calculator, hot plays scanner, slippage-aware Kelly sizing, and unsigned play builders. |
| `noflowers` | NOFLOWERS Multi-Chain Yield & Keepers | `https://noflowers.fyi/mcp` | 7 | Hyperliquid x Montra carry EV, Elysium mYIELD vaults, NOFLOWERS FeeSplitter keeper bounties, and NGU monotonic floor vaults. |
| `surebets` | Surebets.fun Sharp EV & Dutching | `https://surebets.fun/mcp` | 5 | Live multi-book arbitrage scanner, deterministic dutching stake splitter, sharp EV scanner, and Blender binary pm-AMM inspector. |
| `starswar` | Stars War On-Chain Arena | `https://starswar.holosol.xyz/mcp` | 6 | Live Solana Stars War pot scoreboard, early-key dividend math, last-bidder snipe builders, and toroSOL dual-yield combos. |
| `gameception` | Gameception Verifiable Meta-Arena | `https://gameception.games/mcp` | 5 | Unified cross-arena meta-allocator aggregating 25 live verifiable Solana, EVM, Qwencoin, and DeFi combo games with Kelly sizing. |
| `staccstake` | staccstake.fun Up-Only LST Hub | `https://staccstake.fun/mcp` | 4 | Live mainnet toroSOL and stacSOL Sanctum StakePool telemetry, 0% NAV mint Blinks, and deterministic SOL stake-carry sizing. |
| `dcssquared` | Dunn Creative Services Engineering | `https://dcssquared.com/mcp` | 5 | Formal Lean 4 proof index (669 zero-sorry theorems), Metal/OpenCL GPU benchmarks, B2B scope estimation, and $0.05 x402 audit triage. |
| `marchbreak` | March Break Forensic Evidence Archive | `https://marchbreak.fun/mcp` | 3 | Verifiable Pump.fun Q1 and April 2024 Solana mempool cutover forensic archive (Zenodo DOI 10.5281/zenodo.25105435) with filtered x402 queries. |
| `tikpump` | TikPump Live Launch Feed | `https://tikpump.video/mcp` | 4 | Live 9:16 Solana launch and Crystal Plum AI trend feed with d1/d2/d3 velocity derivatives, 9:16 clip card synthesis, and Solana Blinks. |
| `wakinggames-zoo` | Waking Games Zoo Hatchery & Arena | `https://wakinggames.games/mcp` | 6 | Deterministic 10-locus diploid Mendelian creature hatchery, lineage explorer, 6-round arena duels, and AI phenotype fusion on Cloudflare D1. |

## Included Slash Commands

| Command | Purpose |
| --- | --- |
| `/holosol-rpc` | Inspect Holosol 14-chain SuperRPC networks, quote dynamic x402 credit pricing, or execute a free RPC probe |
| `/aichat` | List live AIChat.fyi models, run a $0.0001 multi-model completion, or generate desktop proxy config |
| `/torosol-wrap` | Inspect live toroSOL Sanctum StakePool NAV, /wrap Token-2022 launchpad assets, or quote mint and swap routes |
| `/ftl-compose` | Scan hot 37-DEX Solana LP pools, audit token safety, or compose an atomic single-tx Solana DeFi route |
| `/dcs-audit` | Inspect Dunn Creative Services Lean 4 proof index, GPU benchmarks, B2B scope estimator, or $0.05 x402 audit triage |
| `/gameception` | Rank all 25 live verifiable ecosystem games and compute a cross-arena quarter-Kelly allocation |
| `/staccstake-carry` | Compare live mainnet toroSOL, stacSOL, and native SOL staking yields with deterministic carry sizing |
| `/marchbreak-trace` | Query the March Break Pump.fun Q1 and April 2024 Solana forensic archive (Zenodo DOI 10.5281/zenodo.25105435) |
| `/tikpump-trends` | Read live TikPump 9:16 Solana launches, compute d1/d2/d3 velocity derivatives, or generate a 9:16 clip card |
| `/zoo-hatch` | Hatch a free 10-locus Mendelian Zoo starter creature, inspect lineage, or run an arena duel |

## Companion Skills

Each of the 16 services includes a dedicated workflow skill under `skills/<server-key>/SKILL.md` documenting exact live tool names, recommended call order, fee and risk disclosures, and authentication rules.

## Claude Connectors Directory

Remote MCP servers listed in `.mcp.json` are submitted individually as Connectors in the Anthropic Developer Portal (`https://claude.ai/directory/manage`). See [CONNECTORS.md](CONNECTORS.md) for the complete ready-to-paste submission sheet, live tool inventories, annotation audit, and `/privacy` endpoint readiness status across all 16 hosts.

## Privacy Policy and Data Security

**Privacy Policy:** https://holosol.xyz/privacy

### Data Collection Practices

This plugin contains only static Markdown skills, slash commands, and HTTPS MCP endpoint references in `.mcp.json`. The plugin package itself runs no local executable code, installs no npm or Python dependencies, and collects no local files, environment variables, or credentials from the user's machine.

When you invoke a remote MCP tool listed in `.mcp.json`, Claude sends only the explicit tool arguments you approve to the corresponding HTTPS service operated by Dunn Creative Services (`*.holosol.xyz`, `aichat.fyi`, `torosol.fun`, `lping.fun`, `staccgoldmine.fun`, `noflowers.fyi`, `surebets.fun`, `gameception.games`, `staccstake.fun`, `dcssquared.com`, `marchbreak.fun`, `tikpump.video`, or `wakinggames.games`).

### Usage and Storage

- Request parameters are used strictly to execute the requested read query, quote, calculation, AI model completion, or unsigned transaction build.
- Free and paid endpoints do not request, store, or transmit private keys, wallet seed phrases, or personal health data. All blockchain transaction builders return unsigned payloads for review in the user's own wallet.
- Waking Games Zoo (`wakinggames.games`) persists anonymous game creatures, lineage records, and duel leaderboard entries in Cloudflare D1.
- Paid x402 v2 and Holosol prepaid session requests log only operational telemetry (method class, credit debit, settlement reference, and coarse rate-limit hashes) required for billing integrity and abuse prevention.

### Third-Party Sharing

- Prompts sent to `aichat.fyi` are forwarded to the selected inference provider solely to fulfill the requested model completion.
- On-chain x402 v2 USDC payment proofs are verified and settled via the declared x402 facilitator (`facilitator.payai.network`) and public blockchains (Solana, Base, or X Layer).
- We do not sell user conversation data or share request payloads with third-party advertisers.

### Data Retention

Operational rate-limit counters expire automatically within minutes to 24 hours. Billing settlement receipts and on-chain transaction hashes are retained for accounting and replay protection. You may request deletion of any off-chain operational records associated with a session token by contacting the publisher.

### Security and Contact Information

- All 16 MCP endpoints enforce HTTPS TLS, strict fail-closed x402 v2 signature verification, and zero hardcoded credentials.
- Publisher: Dunn Creative Services (`https://dcssquared.com`)
- Documentation and Security Issues: `https://github.com/staccDOTsol/holosol-claude-plugin/issues`
- Privacy Policy: `https://holosol.xyz/privacy`
- Primary Portal: `https://holosol.xyz`

## License

MIT License. See [LICENSE](LICENSE).
