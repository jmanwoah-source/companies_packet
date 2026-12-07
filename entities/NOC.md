---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 42.58
quant_composite_score: 71.29
market_cap: 83363155200.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 36.66
s5_dtc: 2.42
s5_pc_vol: 0.433
s5_em_5d_pct: 3.58
s5_div: 0.114
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: e45cbed20db1f504a67ab62c7975f24f18639f86eb9b65ff1b000e37674d763c
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.58 / 71.29 |
| Market Cap | $83.36B (Sweet Spot $2B-$80B: No) |
| Price | 586.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.602 / 0.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2838 / 0.2444 / 1.161 |
| Primary 0.45d Spread / OI / DTE | 39.08% / 10 / 39 |
| 25d Skew Norm / 5d Delta | -0.0447 / -0.0194 |
| 25d Call Wing (Spread / OI) | 70.89% / 73.0 |
| 25d Put Wing (Spread / OI) | 85.35% / 1.0 |
| Risk Note |  | convexity_gate: spread 39.1%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.75%), QTUM (1.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 36.66% | 2.42 | 0.4331 | 3.58% | 0.1136 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bearish (-0.50) while the share price rose 0.5% on Dec 6
- **[medium] `options_pc_ratio_extreme`:** NOC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bullish (0.56) while the share price fell 0.7% on Dec 1
<!-- STAGE5_END -->
