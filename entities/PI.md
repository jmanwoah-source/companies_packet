---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -73.43
quant_composite_score: 13.29
market_cap: 5921027806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.44
s5_sv_pct: 47.71
s5_dtc: 6.9
s5_pc_vol: 0.081
s5_em_5d_pct: 8.66
s5_div: 0.116
s5_wc_mat: 0.027
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f579b879262d20bc40bd397325b97ba7328128cb6ec006887e8cffa13dc34727
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.43 / 13.29 |
| Market Cap | $5.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 191.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 1.022 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5561 / 0.7860 / 0.708 |
| Primary 0.45d Spread / OI / DTE | 30.09% / 78 / 28 |
| 25d Skew Norm / 5d Delta | 0.0254 / N/A |
| 25d Call Wing (Spread / OI) | 70.59% / 521.0 |
| 25d Put Wing (Spread / OI) | 71.84% / 107.0 |
| Risk Note |  | convexity_gate: spread 30.1%; OI 78 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.69%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 47.71% | 6.9 | 0.0808 | 8.66% | 0.1164 | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bearish (-0.33) while the share price rose 7.1% on Dec 17
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio fell to the 4th percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PI price up 7.1% with significantly lower volume (0 vs 438.00K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
