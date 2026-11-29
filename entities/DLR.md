---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -66.42
quant_composite_score: 16.79
market_cap: 63240954769.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.65
s5_sv_pct: 36.8
s5_dtc: 2.35
s5_pc_vol: 0.316
s5_em_5d_pct: 5.23
s5_div: 0.048
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: ecfaabb7c84910f197558c917de10d77be188b304bb536cd436e5fe6aa1f60b2
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -66.42 / 16.79 |
| Market Cap | $63.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 167.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.175 / 0.856 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3257 / 0.2980 / 1.093 |
| Primary 0.45d Spread / OI / DTE | 16.06% / 58 / 48 |
| 25d Skew Norm / 5d Delta | 0.2309 / N/A |
| 25d Call Wing (Spread / OI) | 47.42% / 593.0 |
| 25d Put Wing (Spread / OI) | 33.71% / 401.0 |
| Risk Note |  | convexity_gate: OI 58 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.65 | 36.8% | 2.35 | 0.3156 | 5.23% | 0.0475 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $224.00 sits 34% above current price $167.16 for DLR (33 analysts)
- **[medium] `options_skew_extreme`:** DLR 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** DLR shows unusual volume drop: 954.26K vs 2.32M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
