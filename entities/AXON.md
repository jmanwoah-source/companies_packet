---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -50.95
quant_composite_score: 24.52
market_cap: 35896348487.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.93
s5_sv_pct: 67.21
s5_dtc: 3.43
s5_pc_vol: 8.018
s5_em_5d_pct: 7.56
s5_div: 0.146
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: e0d694baac76de4db0a02593f5a8278c6d9898bb86ae6a2224e373012010b7b0
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.95 / 24.52 |
| Market Cap | $35.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 440.81 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.283 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5446 / 0.5561 / 0.979 |
| Primary 0.45d Spread / OI / DTE | 15.84% / 110 / 58 |
| 25d Skew Norm / 5d Delta | 0.0198 / -0.0176 |
| 25d Call Wing (Spread / OI) | 31.82% / 25.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 4.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-22 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 1000% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=67 B=53 C=65 fin={'total': 56, 'adjusted': 56, 'data_coverage': 1.0, 'sub_scores': {'revenue_growth_20': 20, 'margin_profile_20': 0, 'balance_sheet_20': 20, 'cash_liquidity_20': 8, 'profitability_20': 8}, 'gap_bands': []} mc=24485998563 kill=10% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.93 | 67.21% | 3.43 | 8.0177 | 7.56% | 0.1463 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.13) while the share price fell 3.1% on Dec 22
- **[medium] `options_oi_wall_concentration`:** AXON has a large call open-interest wall at the $470 strike for 2027-01-15: 12,286 contracts, 26% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_pc_ratio_extreme`:** AXON put/call volume ratio reached the 97th percentile of its 1-year range (8.02): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
