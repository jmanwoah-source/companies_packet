---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -4.56
quant_composite_score: 47.72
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
s5_d30: 0.0
s5_sv_pct: 68.15
s5_dtc: 2.32
s5_pc_vol: 0.633
s5_em_5d_pct: 7.7
s5_div: null
s5_wc_mat: 0.027
s5_updated: "2026-12-31"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: f400718ad84cc3e85a71accc8d67583d436ab758391a204cfe1a43d8251e96d9
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.56 / 47.72 |
| Market Cap | $24.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.538 / 0.577 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5042 / 0.4623 / 1.091 |
| Primary 0.45d Spread / OI / DTE | 101.37% / 59 / 50 |
| 25d Skew Norm / 5d Delta | -0.0276 / N/A |
| 25d Call Wing (Spread / OI) | 192.00% / 122.0 |
| 25d Put Wing (Spread / OI) | 145.26% / 182.0 |
| Risk Note |  | convexity_gate: spread 101.4%; OI 59 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 68.15% | 2.32 | 0.6333 | 7.7% | None | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ARXS sentiment reads bearish (-0.75) while the share price rose 1.4% on Dec 23
- **[high] `volume_drop_anomaly`:** ARXS shows unusual volume drop: 498.81K vs 2.19M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `insider_sell_signal`:** Insiders at Arxis, Inc. (ARXS) sold $988.6M worth of shares across 8 trades in the past 30 days
<!-- STAGE5_END -->
