---
ticker: INTC
name: "Intel Corp."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -39.57
quant_composite_score: 30.22
market_cap: 289508050000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.1
s5_sv_pct: 33.22
s5_dtc: 1.09
s5_pc_vol: 0.644
s5_em_5d_pct: 10.03
s5_div: 0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: b15536ed671d172fc8707913a189a7463d63e848ea0596968c52207008591abf
---

# Intel Corp. (INTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.57 / 30.22 |
| Market Cap | $289.51B (Sweet Spot $2B-$80B: No) |
| Price | 54.47 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.430 / 0.786 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7281 / 0.9948 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 9.76% / 37 / 46 |
| 25d Skew Norm / 5d Delta | 0.1074 / 0.0339 |
| 25d Call Wing (Spread / OI) | 19.95% / 5.0 |
| 25d Put Wing (Spread / OI) | 8.90% / 82.0 |
| Risk Note |  | convexity_gate: OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.28%), XSD (1.68%), DTCR (1.44%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.1 | 33.22% | 1.09 | 0.6445 | 10.03% | 0.1752 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.21 was 52% above INTC's recorded price of $58.51 (43 analysts)
- **[medium] `price_sentiment_divergence`:** INTC price down 3.3% with lower than average volume (89.53M vs 117.25M average, 0.8x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** INTC 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
