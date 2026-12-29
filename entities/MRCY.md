---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 42.06
quant_composite_score: 71.03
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
s5_d30: -4.01
s5_sv_pct: 48.8
s5_dtc: 10.31
s5_pc_vol: 0.677
s5_em_5d_pct: 6.94
s5_div: 0.041
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c933cb7519fa5bd3432f2bbdb3c5241baede5a3761e9b4612026198a32a17790
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.06 / 71.03 |
| Market Cap | $5.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 87.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.570 / 0.189 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5700 / 0.4542 / 1.255 |
| Primary 0.45d Spread / OI / DTE | 84.88% / 0 / 52 |
| 25d Skew Norm / 5d Delta | 0.0614 / -0.0552 |
| 25d Call Wing (Spread / OI) | 171.43% / 2.0 |
| 25d Put Wing (Spread / OI) | 93.88% / 0.0 |
| Risk Note |  | convexity_gate: spread 84.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (1.68%), SHLD (0.85%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 48.8% | 10.31 | 0.6774 | 6.94% | 0.0405 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** MRCY shows unusual volume drop: 269.32K vs 560.56K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** MRCY shows unusual volume drop: 137.20K vs 591.97K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.3% with lower than average volume (362.76K vs 627.53K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
