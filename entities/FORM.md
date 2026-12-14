---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 55.37
quant_composite_score: 77.69
market_cap: 6011165677.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.35
s5_sv_pct: 43.91
s5_dtc: 2.08
s5_pc_vol: 0.377
s5_em_5d_pct: 11.27
s5_div: -0.058
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 45dd6905faa7d8fa7b3135b5d93793391ab6050f9b6c7c203cbdcc07f0118684
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.37 / 77.69 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 76.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.721 / 0.191 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8265 / 0.9804 / 0.843 |
| Primary 0.45d Spread / OI / DTE | 35.56% / 229 / 32 |
| 25d Skew Norm / 5d Delta | 0.0081 / -0.1948 |
| 25d Call Wing (Spread / OI) | 52.87% / 192.0 |
| 25d Put Wing (Spread / OI) | 45.26% / 388.0 |
| Risk Note |  | convexity_gate: spread 35.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.35 | 43.91% | 2.08 | 0.3769 | 11.27% | -0.0581 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TER]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $137.70 was 79% above FORM's recorded price of $76.67 (10 analysts)
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
