---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -44.81
quant_composite_score: 27.59
market_cap: 29897201478.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.88
s5_sv_pct: 66.51
s5_dtc: 3.43
s5_pc_vol: 8.05
s5_em_5d_pct: 8.73
s5_div: 0.245
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: d864fa4f6c9cd04c613f979c708917cf94421b437a9c00940d04334f5c8f2a43
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.81 / 27.59 |
| Market Cap | $29.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 367.14 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.315 / 0.725 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5881 / 0.6054 / 0.971 |
| Primary 0.45d Spread / OI / DTE | 16.14% / 588 / 35 |
| 25d Skew Norm / 5d Delta | 0.0434 / -0.0148 |
| 25d Call Wing (Spread / OI) | 81.69% / 285.0 |
| 25d Put Wing (Spread / OI) | 66.19% / 133.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.88 | 66.51% | 3.43 | 8.0497 | 8.73% | 0.2448 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.24) while the share price fell 6.0% on Dec 10
- **[medium] `analyst_target_divergence`:** Analyst mean target $527.21 was 36% above AXON's recorded price of $385.31 (19 analysts)
- **[medium] `options_pc_ratio_extreme`:** AXON put/call volume ratio reached the 97th percentile of its 1-year range (8.05): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
