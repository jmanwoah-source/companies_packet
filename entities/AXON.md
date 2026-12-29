---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -54.33
quant_composite_score: 22.84
market_cap: 35873547331.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -41.14
s5_sv_pct: 56.72
s5_dtc: 4.42
s5_pc_vol: 2.702
s5_em_5d_pct: 7.42
s5_div: -0.263
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 67b6786d6f2f2e482f3ce7ce04c12b2f73172cb4b6dbe68034f8cd64e26d01d2
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.33 / 22.84 |
| Market Cap | $35.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 440.53 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.270 / 0.787 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5403 / 0.5140 / 1.051 |
| Primary 0.45d Spread / OI / DTE | 25.96% / 110 / 52 |
| 25d Skew Norm / 5d Delta | 0.0900 / 0.0839 |
| 25d Call Wing (Spread / OI) | 72.34% / 44.0 |
| 25d Put Wing (Spread / OI) | 62.94% / 15.0 |
| Risk Note |  | convexity_gate: spread 26.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -41.14 | 56.72% | 4.42 | 2.7018 | 7.42% | -0.2627 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** AXON price up 3.9% with lower than average volume (769.74K vs 1.48M average, 0.5x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.40) while the share price fell 1.9% on Dec 23
- **[medium] `options_oi_wall_concentration`:** AXON has a large call open-interest wall at the $470 strike for 2027-01-15: 12,285 contracts, 26% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
