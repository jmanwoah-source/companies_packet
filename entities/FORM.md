---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 71.96
quant_composite_score: 85.98
market_cap: 6601541020.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 40.33
s5_dtc: 2.08
s5_pc_vol: 0.351
s5_em_5d_pct: 10.52
s5_div: 0.035
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 27efe4148ffd3a44fba236107e9e4cc1a85a2affc38621da289691ed6d72b061
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.96 / 85.98 |
| Market Cap | $6.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.874 / 0.103 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7889 / 0.9288 / 0.849 |
| Primary 0.45d Spread / OI / DTE | 24.79% / 6 / 59 |
| 25d Skew Norm / 5d Delta | 0.0725 / -0.1039 |
| 25d Call Wing (Spread / OI) | 42.86% / 5.0 |
| 25d Put Wing (Spread / OI) | 25.74% / 19.0 |
| Risk Note |  | convexity_gate: spread 24.8%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 40.33% | 2.08 | 0.3511 | 10.52% | 0.0345 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $135.20 was 60% above FORM's recorded price of $84.26 (10 analysts)
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** FORM price up 8.8% with significantly lower volume (0 vs 1.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
