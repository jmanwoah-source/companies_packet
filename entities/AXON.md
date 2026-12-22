---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -54.02
quant_composite_score: 22.99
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
s5_d30: -32.07
s5_sv_pct: 75.4
s5_dtc: 3.43
s5_pc_vol: 0.159
s5_em_5d_pct: 7.97
s5_div: 0.198
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: ac4a12c4990a611f5aa559b007d3d5b27f944d592e25a818b32fa08575be7d5a
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.02 / 22.99 |
| Market Cap | $35.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 440.81 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5709 / 0.5408 / 1.056 |
| Primary 0.45d Spread / OI / DTE | 12.69% / 100 / 59 |
| 25d Skew Norm / 5d Delta | 0.0606 / -0.0028 |
| 25d Call Wing (Spread / OI) | 72.88% / 10.0 |
| 25d Put Wing (Spread / OI) | 36.25% / 4.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -32.07 | 75.4% | 3.43 | 0.1587 | 7.97% | 0.1975 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $521.85 was 25% above AXON's recorded price of $414.61 (20 analysts)
- **[high] `options_pc_ratio_extreme`:** AXON put/call volume ratio fell to the 1st percentile of its 1-year range (0.16): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** AXON price up 6.0% with significantly lower volume (0 vs 1.43M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
