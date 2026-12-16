---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 53.78
quant_composite_score: 76.89
market_cap: 6011165677.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.04
s5_sv_pct: 52.38
s5_dtc: 2.08
s5_pc_vol: 0.968
s5_em_5d_pct: 11.48
s5_div: -0.03
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ec8ebe014e5e52e98f0809e46a732d1539bf1e14d07ce1f3711a7aaf6020e5bd
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.78 / 76.89 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 76.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.677 / 0.166 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8949 / 0.9465 / 0.946 |
| Primary 0.45d Spread / OI / DTE | 35.97% / 235 / 30 |
| 25d Skew Norm / 5d Delta | 0.0617 / -0.1868 |
| 25d Call Wing (Spread / OI) | 66.67% / 203.0 |
| 25d Put Wing (Spread / OI) | 68.46% / 158.0 |
| Risk Note |  | convexity_gate: spread 36.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.04 | 52.38% | 2.08 | 0.9677 | 11.48% | -0.0303 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]], [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $137.70 was 88% above FORM's recorded price of $73.16 (10 analysts)
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** FORM price down 4.8% with significantly lower volume (0 vs 1.15M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
