---
description: Query the March Break Pump.fun Q1 and April 2024 Solana forensic archive (Zenodo DOI 10.5281/zenodo.25105435)
---

Use the `marchbreak` MCP server (`https://marchbreak.fun/mcp`) for: $ARGUMENTS

1. Call `marchbreak_evidence_summary` and `marchbreak_evidence_files` to retrieve canonical Zenodo DOI, PubPeer links, and SHA-256 verified file URLs.
2. If the user asks for filtered rows or date slices, call `marchbreak_evidence_query` ($0.001 x402 v2 USDC) on `pumpfun-q1-rates.csv`, `march-timing-checks.json`, `q1-chart-inputs.json`, or `april-decoded-daily-audit.json`.
