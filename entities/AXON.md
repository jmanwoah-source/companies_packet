---
ticker: AXON
name: "Axon Enterprise, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -44.81
quant_composite_score: 27.59
market_cap: 32090998416.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.11
s5_sv_pct: 62.65
s5_dtc: 3.43
s5_pc_vol: 1.518
s5_em_5d_pct: 8.25
s5_div: 0.206
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a31ba1c67afaeb0731c94166640d6efefc023c68dfab238c1b01153b2c488b34
---

# Axon Enterprise, Inc. (AXON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.81 / 27.59 |
| Market Cap | $32.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 394.08 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.340 / 0.750 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6010 / 0.5903 / 1.018 |
| Primary 0.45d Spread / OI / DTE | 32.13% / 125 / 32 |
| 25d Skew Norm / 5d Delta | -0.0233 / -0.0746 |
| 25d Call Wing (Spread / OI) | 62.43% / 273.0 |
| 25d Put Wing (Spread / OI) | 47.31% / 585.0 |
| Risk Note |  | convexity_gate: spread 32.1% |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.11 | 62.65% | 3.43 | 1.5177 | 8.25% | 0.2065 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $521.85 was 32% above AXON's recorded price of $394.08 (20 analysts)
- **[medium] `options_oi_wall_concentration`:** AXON has a large call open-interest wall at the $470 strike for 2027-01-15: 10,232 contracts, 18% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** AXON sentiment reads bullish (0.24) while the share price fell 6.0% on Dec 10
<!-- STAGE5_END -->
