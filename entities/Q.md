---
ticker: Q
name: "Qnity Electronics, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -9.6
quant_composite_score: 45.2
market_cap: 22206675602.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 40.04
s5_dtc: 2.42
s5_pc_vol: 3.638
s5_em_5d_pct: 7.97
s5_div: 0.195
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c389cdac1627578d2340ead3316d3407e09eba85908641c1135670e789d9acc6
---

# Qnity Electronics, Inc. (Q)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.60 / 45.20 |
| Market Cap | $22.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.23 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.470 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5606 / 0.7171 / 0.782 |
| Primary 0.45d Spread / OI / DTE | 61.02% / 23 / 35 |
| 25d Skew Norm / 5d Delta | 0.0489 / N/A |
| 25d Call Wing (Spread / OI) | 98.90% / 55.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 83.0 |
| Risk Note |  | convexity_gate: spread 61.0%; OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENTG]], [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 40.04% | 2.42 | 3.6375 | 7.97% | 0.1951 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENTG]], [[MKSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $173.30 was 67% above Q's recorded price of $103.38 (10 analysts)
- **[medium] `sentiment_price_divergence`:** Q sentiment reads bullish (1.00) while the share price fell 6.9% on Dec 10
- **[medium] `options_skew_extreme`:** Q 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
