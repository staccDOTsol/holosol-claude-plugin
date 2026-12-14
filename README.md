# Holosol Developer, AI, Lean 4 and Zoo Suite (Claude Plugin)

Connect Claude in claude.ai, Cowork, and Claude Code to five first-party remote Streamable HTTP MCP servers operated by Dunn Creative Services:

1. **Holosol SuperRPC** (https://holosol.xyz/mcp): Read-only 14-chain Solana and EVM JSON-RPC probes, dynamic RPC credit pricing quotes, read-only cross-chain bridge fee comparisons, and bare-metal fleet telemetry.
2. **AIChat.fyi** (https://aichat.fyi/mcp): Self-hosted open-weight `staccs/*` LLM inference running on Dunn Creative Services bare-metal GPUs (never resells third-party commercial AI API credentials).
3. **Dunn Creative Services Engineering** (https://dcssquared.com/mcp): Formal Lean 4 proof index (669 zero-sorry theorems), Apple Metal and OpenCL GPU kernel benchmarks, and engineering scope estimates.
4. **March Break Forensic Archive** (https://marchbreak.fun/mcp): Read-only historical Q1 and April 2024 Solana mempool cutover research archive backed by Zenodo DOI 10.5281/zenodo.25105435.
5. **Waking Games Zoo** (https://wakinggames.games/mcp): Deterministic 10-locus diploid Mendelian creature hatchery, lineage explorer, and turn-based arena duel game backed by Cloudflare D1 (creates anonymous creature and duel records in D1).

## Important Disclosures

- **Not Financial or Legal Advice**: All blockchain telemetry, bridge fee comparisons, mathematical models, and historical archival data are strictly for informational and technical reference and do not constitute professional financial, investment, or legal advice.
- **No Cryptocurrency Transaction Construction or Signing**: None of the bundled MCP tools construct, prepare, sign, or broadcast cryptocurrency transactions, transfers, swaps, or orders. Metered endpoints return standard HTTP 402 pricing metadata unless accompanied by a prepaid session key or external payment receipt.
- **First-Party Open-Weight Inference Only**: `aichat.fyi` runs our own self-hosted open-weight models on our own GPU infrastructure.
- **State Writes Disclosed**: `wakinggames.games` creates and updates anonymous game creatures, breeding records, and duel leaderboard rows in Cloudflare D1. All other included tools are non-destructive read or inference queries.

## Quick Start

```bash
claude plugin marketplace add staccDOTsol/holosol-claude-plugin
claude plugin install holosol-suite@holosol-marketplace
```

## Privacy Policy and Support

- Privacy Policy: https://holosol.xyz/privacy
- Support and Issues: https://github.com/staccDOTsol/holosol-claude-plugin/issues
- Publisher: Dunn Creative Services (https://dcssquared.com)

This plugin contains static Markdown skills, slash commands, and HTTPS MCP server definitions only. It runs no local executable code and collects no personal data, emails, addresses, or private keys. Operational telemetry counters expire within 24 hours; anonymous game records on Waking Games Zoo persist in Cloudflare D1.

## License

MIT License. See [LICENSE](LICENSE).
