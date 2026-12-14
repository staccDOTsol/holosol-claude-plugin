---
name: marchbreak
description: Use when the user wants to query the read-only March Break historical Solana mempool cutover research archive and SHA-256 verified archival files.
---

# March Break Forensic Archive

## Workflow

1. Call `marchbreak_evidence_summary` for an overview of the historical Q1 and April 2024 Solana mempool cutover dataset.
2. Call `marchbreak_evidence_files` to list all 13 SHA-256 verified archival CSV, JSON, Markdown, and image files.
3. Call `marchbreak_evidence_query` for filtered historical queries (returns HTTP 402 pricing metadata if unauthenticated; strictly read-only archive query).

## Disclosures

- Strictly read-only historical research data; not legal, compliance, or financial advice.
- Non-custodial: never initiates, prepares, signs, or submits cryptocurrency transactions.
