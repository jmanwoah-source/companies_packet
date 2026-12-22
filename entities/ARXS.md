---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -15.79
quant_composite_score: 42.1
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
wiki_state_hash: 4f6c4e23675d8bbce997561ef160f6c58c8e9d5c9a5dbc2f918b9f26b9655706
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.79 / 42.10 |
| Market Cap | $23.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 55.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.466 / 0.601 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5464 / 0.5230 / 1.045 |
| Primary 0.45d Spread / OI / DTE | 36.36% / 1229 / 59 |
| 25d Skew Norm / 5d Delta | -0.0701 / -0.4509 |
| 25d Call Wing (Spread / OI) | 81.32% / 40.0 |
| 25d Put Wing (Spread / OI) | 111.11% / 182.0 |
| Risk Note |  | convexity_gate: spread 36.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 36, tag: CLEAN_WINDOW)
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
