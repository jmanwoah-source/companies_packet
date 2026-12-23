---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 72.1
quant_composite_score: 86.05
market_cap: 79651022880.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -49.03
s5_sv_pct: 43.36
s5_dtc: 2.69
s5_pc_vol: 0.781
s5_em_5d_pct: 3.16
s5_div: 0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 443df278a582b1c27e9136bd27591499521f10d03b78baa5476a5a144e689e5b
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.10 / 86.05 |
| Market Cap | $79.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 560.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.904 / 0.131 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2809 / 0.2583 / 1.087 |
| Primary 0.45d Spread / OI / DTE | 31.63% / 56 / 58 |
| 25d Skew Norm / 5d Delta | 0.0694 / -0.0554 |
| 25d Call Wing (Spread / OI) | 82.35% / 88.0 |
| 25d Put Wing (Spread / OI) | 64.73% / 10.0 |
| Risk Note |  | convexity_gate: spread 31.6%; OI 56 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.38%), QTUM (1.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -49.03 | 43.36% | 2.69 | 0.7814 | 3.16% | 0.0286 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NOC 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NOC price down 2.5% with significantly lower volume (0 vs 769.24K average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 23% of volume, well above its 20-day avg of 13%
<!-- STAGE5_END -->
