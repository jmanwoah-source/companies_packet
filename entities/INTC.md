---
ticker: INTC
name: "Intel Corp."
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -60.38
quant_composite_score: 19.81
market_cap: 289508050000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.32
s5_sv_pct: 32.96
s5_dtc: 1.09
s5_pc_vol: 0.804
s5_em_5d_pct: 9.69
s5_div: -0.046
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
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
- signal/sympathy_lag
wiki_state_hash: 5dcd8e5b90f1de1a65da3580eca2e67ad6cd82b572ccfb6cd848a8900d371e8f
---

# Intel Corp. (INTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -60.38 / 19.81 |
| Market Cap | $289.51B (Sweet Spot $2B-$80B: No) |
| Price | 54.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.295 / 0.889 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7001 / 1.0243 / 0.683 |
| Primary 0.45d Spread / OI / DTE | 31.21% / 6 / 49 |
| 25d Skew Norm / 5d Delta | 0.0568 / -0.0744 |
| 25d Call Wing (Spread / OI) | 106.93% / 0.0 |
| 25d Put Wing (Spread / OI) | 75.36% / 0.0 |
| Risk Note |  | convexity_gate: spread 31.2%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.15%), XSD (1.68%), DTCR (1.31%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.32 | 32.96% | 1.09 | 0.8041 | 9.69% | -0.0463 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GFS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.21 was 41% above INTC's $63.06 price on Dec 4 (43 analysts)
- **[medium] `price_sentiment_divergence`:** INTC price down 3.3% with lower than average volume (89.53M vs 117.25M average, 0.8x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** INTC 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
