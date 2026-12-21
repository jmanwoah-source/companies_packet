---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -24.92
quant_composite_score: 37.54
market_cap: 23793373152.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.93
s5_sv_pct: 22.89
s5_dtc: 8.8
s5_pc_vol: 12.5
s5_em_5d_pct: 7.22
s5_div: 0.064
s5_wc_mat: 0.027
s5_updated: "2026-12-18"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: b3e055d0366cb1e29769fb28c12ed1f7cfce322784774714105a28efa3ba4de8
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.92 / 37.54 |
| Market Cap | $23.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 55.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.385 / 0.601 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5378 / 0.5649 / 0.952 |
| Primary 0.45d Spread / OI / DTE | 29.27% / 1228 / 60 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 133.33% / 182.0 |
| Risk Note |  | convexity_gate: spread 29.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.93 | 22.89% | 8.8 | 12.5 | 7.22% | 0.0636 | 0.027 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HWM]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bullish (1.00) while the share price fell 1.5% on Dec 15
- **[medium] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 1.02M vs 2.11M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $989.0M worth of shares across 8 trades in the past 30 days
<!-- STAGE5_END -->
