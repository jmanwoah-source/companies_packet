---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -54.41
quant_composite_score: 22.79
market_cap: 6628946595.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.54
s5_sv_pct: 62.94
s5_dtc: 6.9
s5_pc_vol: 0.204
s5_em_5d_pct: 8.32
s5_div: -0.02
s5_wc_mat: 0.027
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 54fc926abef3599776370b9d131932ccd136b418a72b8163174b8ece4bcdb253
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.41 / 22.79 |
| Market Cap | $6.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 214.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.777 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6961 / 0.6099 / 1.141 |
| Primary 0.45d Spread / OI / DTE | 18.75% / 13 / 57 |
| 25d Skew Norm / 5d Delta | 0.0394 / 0.0140 |
| 25d Call Wing (Spread / OI) | 34.07% / 0.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 0.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.54 | 62.94% | 6.9 | 0.204 | 8.32% | -0.0201 | 0.027 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on PI surged to 34% of volume, well above its 20-day avg of 21%
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 99th percentile of its 1-year range (12.27): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PI price down 2.4% with lower than average volume (266.30K vs 437.98K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
