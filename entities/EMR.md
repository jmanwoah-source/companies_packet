---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 53.9
quant_composite_score: 76.95
market_cap: 91605228000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.83
s5_sv_pct: 32.18
s5_dtc: 3.32
s5_pc_vol: 1.077
s5_em_5d_pct: 4.33
s5_div: -0.05
s5_wc_mat: 0.123
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e3e1f605ee0602baf7ce755f570928647190c4d3f3909f19c9441c082856f3fb
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 53.90 / 76.95 |
| Market Cap | $91.61B (Sweet Spot $2B-$80B: No) |
| Price | 166.98 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.920 / 0.408 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3184 / 0.4013 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 17.91% / 4 / 46 |
| 25d Skew Norm / 5d Delta | 0.0537 / 0.1013 |
| 25d Call Wing (Spread / OI) | 31.41% / 1.0 |
| 25d Put Wing (Spread / OI) | 75.27% / 0.0 |
| Risk Note |  | convexity_gate: OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.81%), GRID (0.46%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.83 | 32.18% | 3.32 | 1.0771 | 4.33% | -0.0504 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.25) while the share price fell 1.9% on Dec 6
- **[medium] `options_skew_extreme`:** EMR 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
