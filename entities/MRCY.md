---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 38.96
quant_composite_score: 69.48
market_cap: 5307542064.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.63
s5_sv_pct: 34.66
s5_dtc: 10.31
s5_pc_vol: 0.035
s5_em_5d_pct: 6.39
s5_div: -0.099
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 480e5b857875b2972c9939ea45be77ff96df606e5a4fb940abf9e9f2b9f8480e
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.96 / 69.48 |
| Market Cap | $5.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 87.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.539 / 0.189 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5705 / 0.4510 / 1.265 |
| Primary 0.45d Spread / OI / DTE | 76.11% / 0 / 51 |
| 25d Skew Norm / 5d Delta | 0.0990 / -0.0176 |
| 25d Call Wing (Spread / OI) | 180.49% / 2.0 |
| 25d Put Wing (Spread / OI) | 108.66% / 0.0 |
| Risk Note |  | convexity_gate: spread 76.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (1.68%), SHLD (0.85%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.63 | 34.66% | 10.31 | 0.0345 | 6.39% | -0.0985 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** MRCY shows unusual volume drop: 269.32K vs 560.56K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** MRCY shows unusual volume drop: 137.20K vs 591.97K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.3% with lower than average volume (362.76K vs 627.53K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
