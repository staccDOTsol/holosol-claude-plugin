---
name: marchbreak
description: Use when the user asks about the March Break Pump.fun Q1 or April 2024 Solana mempool cutover trace, wants verifiable CSV/JSON evidence file links, or wants filtered queries over the published datasets.
---

# March Break Forensic Evidence Archive (`marchbreak.fun`)

Remote MCP server: `https://marchbreak.fun/mcp`
Discovery and docs: `https://marchbreak.fun/llms.txt` and `https://marchbreak.fun/.well-known/x402.json`

## Workflow

1. Call `marchbreak_evidence_summary` to cite the exact Zenodo DOI (`10.5281/zenodo.25105435`), PubPeer record, and dataset scope.
2. Call `marchbreak_evidence_files` to list all 13 SHA-256 verified downloadable CSV, JSON, Markdown, Python, PNG, and ZIP artifacts.
3. Call `marchbreak_evidence_query` ($0.001 x402 v2 USDC) to filter `pumpfun-q1-rates.csv`, `march-timing-checks.json`, `q1-chart-inputs.json`, or `april-decoded-daily-audit.json` by date range, metric, or limit.

## Live MCP Tools (3)

- `marchbreak_evidence_summary`: Get March Break forensic evidence summary
- `marchbreak_evidence_files`: List downloadable March Break evidence files
- `marchbreak_evidence_query`: Query filtered Pump.fun Q1 and April evidence

## Auth and Safety Rules

- Auth mode: No auth for summary and evidence file listing; $0.001 x402 v2 USDC or X-Holosol-Session for structured dataset queries.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
