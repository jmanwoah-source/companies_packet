---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: WATCHLIST
net_score: -79.79
quant_composite_score: 10.11
market_cap: 12485971107.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 64.1
s5_dtc: 1.38
s5_pc_vol: 1.575
s5_em_5d_pct: 13.26
s5_div: 0.366
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 8921c51c1ea8726b2f120a5739b43edd239f86393cfc91fa24b912137ad5c310
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -79.79 / 10.11 |
| Market Cap | $12.49B (Sweet Spot $2B-$80B: Yes) |
| Price | 413.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.120 / 1.049 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8346 / 1.3782 / 0.606 |
| Primary 0.45d Spread / OI / DTE | 50.87% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1199 / N/A |
| 25d Call Wing (Spread / OI) | 61.94% / 0.0 |
| 25d Put Wing (Spread / OI) | 45.44% / 6.0 |
| Risk Note |  | convexity_gate: spread 50.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.15%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 64.1% | 1.38 | 1.5745 | 13.26% | 0.3658 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $699.17 sits 69% above current price $413.31 for SITM (12 analysts)
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SITM price up 7.0% with lower than average volume (346.62K vs 666.03K average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
