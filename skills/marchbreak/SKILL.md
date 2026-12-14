---
name: marchbreak
description: Use when the user wants to query the read-only March Break historical Solana mempool cutover forensic archive (Zenodo DOI 10.5281/zenodo.25105435) and SHA-256 verified archival files.
---

# March Break Forensic Archive (`marchbreak.fun`)

Remote MCP server: https://marchbreak.fun/mcp
Documentation: https://marchbreak.fun/llms.txt
Privacy Policy: https://marchbreak.fun/privacy

## Workflow

1. Call `marchbreak_evidence_summary` for an overview of the historical Q1 and April 2024 Solana mempool cutover dataset and Zenodo DOI 10.5281/zenodo.25105435.
2. Call `marchbreak_evidence_files` to list all 13 SHA-256 verified archival CSV, JSON, Markdown, and image files.
3. Call `marchbreak_evidence_query` for filtered historical queries (returns HTTP 402 pricing metadata if unauthenticated; read-only archive query only).

## Disclosures and Safety Rules

- Strictly read-only historical research data; not legal, compliance, or financial advice.
- Non-custodial: never initiates, prepares, signs, or submits cryptocurrency transactions.
