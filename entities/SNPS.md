---
ticker: SNPS
name: "Synopsys, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -66.19
quant_composite_score: 16.91
market_cap: 77890714767.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 38.36
s5_sv_pct: 43.88
s5_dtc: 3.8
s5_pc_vol: 0.754
s5_em_5d_pct: 8.04
s5_div: -0.263
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 93153415331c281095bb1f1e8168836279a5b6c11006c4045758320d4102e341
---

# Synopsys, Inc. (SNPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.19 / 16.91 |
| Market Cap | $77.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 406.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.343 / 1.020 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4564 / 0.5472 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 27.25% / 155 / 37 |
| 25d Skew Norm / 5d Delta | 0.1039 / 0.0612 |
| 25d Call Wing (Spread / OI) | 15.13% / 691.0 |
| 25d Put Wing (Spread / OI) | 52.96% / 551.0 |
| Risk Note |  | convexity_gate: spread 27.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -1, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (2.26%), QTUM (1.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CDNS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 38.36 | 43.88% | 3.8 | 0.754 | 8.04% | -0.2628 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SNPS surged to 32% of volume, well above its 20-day avg of 13%
- **[high] `mentions_3std_deviation`:** SNPS Mentions is significantly above, 5.7 standard deviations above baseline (current: 53.00, baseline: 12.45)
- **[medium] `mention_anomaly`:** SNPS experiencing significant mention volume spike: 53 mentions (3.9σ above its recent baseline)
<!-- STAGE5_END -->
