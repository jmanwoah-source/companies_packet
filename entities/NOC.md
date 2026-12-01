---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 32.44
quant_composite_score: 66.22
market_cap: 79764674080.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.78
s5_sv_pct: 36.16
s5_dtc: 2.42
s5_pc_vol: 1.991
s5_em_5d_pct: 3.85
s5_div: 0.343
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: dec9858fe3836058dd298dda42f7044b404ec6564ed2680bb3396a4dfd9fedab
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.44 / 66.22 |
| Market Cap | $79.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 561.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.636 / 0.350 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2647 / 0.2525 / 1.048 |
| Primary 0.45d Spread / OI / DTE | 50.30% / 4 / 45 |
| 25d Skew Norm / 5d Delta | -0.0253 / N/A |
| 25d Call Wing (Spread / OI) | 107.69% / 67.0 |
| 25d Put Wing (Spread / OI) | 15.57% / 1566.0 |
| Risk Note |  | convexity_gate: spread 50.3%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (8.94%), QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.78 | 36.16% | 2.42 | 1.9912 | 3.85% | 0.343 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_anomaly`:** NOC showing significant sentiment anomaly: 0.86 (2.9σ above its recent baseline)
- **[medium] `sentiment_3std_deviation`:** NOC Sentiment is significantly above, 3.5 standard deviations above baseline (current: 0.86, baseline: 0.25)
- **[high] `options_pc_ratio_extreme`:** NOC put/call volume ratio fell to the 0th percentile of its 1-year range (0.06): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
