---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -53.13
quant_composite_score: 23.44
market_cap: 29897201478.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.48
s5_sv_pct: 58.59
s5_dtc: 3.43
s5_pc_vol: 1.428
s5_em_5d_pct: 8.39
s5_div: 0.113
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: f39ddc6644bc94195d264ad0d5b25ee08fd35a43dd29f84d72b075d1587f0832
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.13 / 23.44 |
| Market Cap | $29.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 367.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.276 / 0.779 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5894 / 0.5508 / 1.070 |
| Primary 0.45d Spread / OI / DTE | 27.31% / 586 / 36 |
| 25d Skew Norm / 5d Delta | 0.0506 / -0.0304 |
| 25d Call Wing (Spread / OI) | 80.63% / 285.0 |
| 25d Put Wing (Spread / OI) | 59.72% / 545.0 |
| Risk Note |  | convexity_gate: spread 27.3% |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.48 | 58.59% | 3.43 | 1.4282 | 8.39% | 0.1126 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $527.21 was 28% above AXON's recorded price of $409.90 (19 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AXON surged to 174% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.23) while the share price fell 2.9% on Dec 9
<!-- STAGE5_END -->
