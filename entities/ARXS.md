---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -16.82
quant_composite_score: 41.59
market_cap: 23793373152.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 33.86
s5_dtc: 8.8
s5_pc_vol: 0.004
s5_em_5d_pct: 7.08
s5_div: 0.0
s5_wc_mat: 0.027
s5_updated: "2026-12-23"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 81e22e4843363e4ced962614b4a3c40e7094165cbdd7c0eec9133b852ab79238
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.82 / 41.59 |
| Market Cap | $23.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 55.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.457 / 0.601 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5240 / 0.5243 / 0.999 |
| Primary 0.45d Spread / OI / DTE | 29.41% / 1229 / 58 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 160.56% / 183.0 |
| Risk Note |  | convexity_gate: spread 29.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 33.86% | 8.8 | 0.0045 | 7.08% | 0.0 | 0.027 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HWM]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** ARXS price down 3.2% with significantly lower volume (755.85K vs 2.18M average, 0.3x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 755.85K vs 2.18M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bullish (1.00) while the share price fell 1.5% on Dec 15
<!-- STAGE5_END -->
