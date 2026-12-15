---
ticker: GEV
name: "GE Vernova Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -8.9
quant_composite_score: 45.55
market_cap: 181285262815.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.92
s5_sv_pct: 46.93
s5_dtc: 2.61
s5_pc_vol: 0.793
s5_em_5d_pct: 7.91
s5_div: -0.038
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 77cbcdafe18ba3c472c1a2ae5ad7f3f39d2c4c95a288f2493eb72d784cf16633
---

# GE Vernova Inc. (GEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.90 / 45.55 |
| Market Cap | $181.29B (Sweet Spot $2B-$80B: No) |
| Price | 684.93 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.552 / 0.628 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5621 / 0.7195 / 0.781 |
| Primary 0.45d Spread / OI / DTE | 3.27% / 216 / 31 |
| 25d Skew Norm / 5d Delta | 0.1240 / 0.0350 |
| 25d Call Wing (Spread / OI) | 4.23% / 670.0 |
| 25d Put Wing (Spread / OI) | 2.47% / 365.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.87%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.92 | 46.93% | 2.61 | 0.7931 | 7.91% | -0.0383 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1116.46 was 58% above GEV's recorded price of $703.58 (33 analysts)
- **[medium] `options_skew_extreme`:** GEV 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** GEV price up 2.7% with significantly lower volume (0 vs 3.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
