---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -23.63
quant_composite_score: 38.18
market_cap: 24383042494.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 38.35
s5_dtc: 2.32
s5_pc_vol: 4.0
s5_em_5d_pct: 6.87
s5_div: 0.047
s5_wc_mat: 0.027
s5_updated: "2026-12-28"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 97c4f8c45691110c6f8050b7c46aca541dc0139489d2d66eff13a0d1ab391f34
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.63 / 38.18 |
| Market Cap | $24.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.472 / 0.677 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5232 / 0.4956 / 1.056 |
| Primary 0.45d Spread / OI / DTE | 33.85% / 1229 / 53 |
| 25d Skew Norm / 5d Delta | -0.0377 / 0.2483 |
| 25d Call Wing (Spread / OI) | 90.11% / 40.0 |
| 25d Put Wing (Spread / OI) | 168.42% / 182.0 |
| Risk Note |  | convexity_gate: spread 33.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 30, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 38.35% | 2.32 | 4.0 | 6.87% | 0.0467 | 0.027 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HWM]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bearish (-0.75) while the share price rose 1.4% on Dec 23
- **[high] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 498.81K vs 2.19M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $988.6M worth of shares across 8 trades in the past 30 days
<!-- STAGE5_END -->
