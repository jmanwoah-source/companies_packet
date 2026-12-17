---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -44.66
quant_composite_score: 27.67
market_cap: 23242441212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.94
s5_sv_pct: 40.71
s5_dtc: 8.8
s5_pc_vol: 0.046
s5_em_5d_pct: 7.42
s5_div: 0.576
s5_wc_mat: 0.027
s5_updated: "2026-12-17"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 20e030250cd0a57bd4ff862ae69bbb5446e39912aefabff2421d649188044e73
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.66 / 27.67 |
| Market Cap | $23.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.373 / 0.781 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5136 / 0.5838 / 0.880 |
| Primary 0.45d Spread / OI / DTE | 126.67% / 74 / 29 |
| 25d Skew Norm / 5d Delta | 0.3808 / N/A |
| 25d Call Wing (Spread / OI) | 185.71% / 69.0 |
| 25d Put Wing (Spread / OI) | 144.09% / 28.0 |
| Risk Note |  | convexity_gate: spread 126.7%; OI 74 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.94 | 40.71% | 8.8 | 0.0457 | 7.42% | 0.5756 | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bullish (1.00) while the share price fell 1.5% on Dec 15
- **[medium] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 1.02M vs 2.11M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $989.0M worth of shares across 8 trades in the past 30 days
<!-- STAGE5_END -->
