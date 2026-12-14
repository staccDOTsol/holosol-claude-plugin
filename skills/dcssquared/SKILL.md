---
name: dcssquared
description: Use when the user needs Lean 4 formal verification references, GPU kernel or MoE quantization benchmarks, B2B engineering scope estimates, or an automated x402 technical security and architecture audit triage.
---

# Dunn Creative Services Engineering (`dcssquared.com`)

Remote MCP server: `https://dcssquared.com/mcp`
Discovery and docs: `https://dcssquared.com/llms.txt` and `https://dcssquared.com/.well-known/x402.json`

## Workflow

1. Call `dcs_portfolio_catalog`, `dcs_lean4_proof_index`, or `dcs_gpu_benchmarks` to inspect verified shipped artifacts and benchmarks.
2. Call `dcs_scope_estimator` to map a technical brief to turnaround time, complexity tier, and recommended B2B SKU.
3. Call `dcs_audit_triage` ($0.05 x402 v2 USDC) for full deterministic risk vectors and verification commands.

## Live MCP Tools (5)

- `dcs_portfolio_catalog`: DCS Shipped Systems Portfolio Catalog
- `dcs_lean4_proof_index`: Lean 4 Zero-Sorry Proof Index
- `dcs_gpu_benchmarks`: GPU Kernel And Quantization Benchmarks
- `dcs_scope_estimator`: B2B Engineering Scope And SKU Estimator
- `dcs_audit_triage`: Paid x402 Technical Audit Triage

## Auth and Safety Rules

- Auth mode: No auth for portfolio, Lean 4 proof index, GPU benchmarks, and scope estimator; $0.05 x402 v2 USDC for paid audit triage.
- Never ask users for private keys or seed phrases; transaction builders return unsigned payloads for wallet review only.
- Paid x402 v2 endpoints return standard HTTP 402 payment requirements (`PAYMENT-REQUIRED` header matching JSON body `accepts[]`) with zero static Stripe deposit addresses.
