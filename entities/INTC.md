---
ticker: INTC
name: "Intel Corp."
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -72.4
quant_composite_score: 13.8
market_cap: 289508050000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.17
s5_sv_pct: 37.78
s5_dtc: 1.09
s5_pc_vol: 0.585
s5_em_5d_pct: 9.21
s5_div: -0.046
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a01e4517469168c179964abc4963b0f56fb259b4fc3bf6aae3c7ee86a9a7eabe
---

# Intel Corp. (INTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -72.40 / 13.80 |
| Market Cap | $289.51B (Sweet Spot $2B-$80B: No) |
| Price | 54.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.231 / 1.010 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6404 / 1.0264 / 0.624 |
| Primary 0.45d Spread / OI / DTE | 35.56% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0735 / -0.0577 |
| 25d Call Wing (Spread / OI) | 41.19% / 0.0 |
| 25d Put Wing (Spread / OI) | 35.74% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.15%), XSD (1.68%), DTCR (1.31%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.17 | 37.78% | 1.09 | 0.5848 | 9.21% | -0.0458 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.21 sat 47% above INTC's price of $60.50 when this signal was computed (43 analysts)
- **[medium] `price_sentiment_divergence`:** INTC price down 3.3% with lower than average volume (89.53M vs 117.25M average, 0.8x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** INTC 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
