---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -56.19
quant_composite_score: 21.91
market_cap: 126619920000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 33.24
s5_dtc: 2.31
s5_pc_vol: 1.36
s5_em_5d_pct: 6.94
s5_div: 0.072
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 71d81e2a3f8539831bfda43e2aaa0dc9113b36b8bc64a7ab55e674add83cc096
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.19 / 21.91 |
| Market Cap | $126.62B (Sweet Spot $2B-$80B: No) |
| Price | 325.92 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.315 / 0.855 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4246 / 0.7622 / 0.557 |
| Primary 0.45d Spread / OI / DTE | 7.23% / 221 / 46 |
| 25d Skew Norm / 5d Delta | 0.0996 / N/A |
| 25d Call Wing (Spread / OI) | 28.57% / 521.0 |
| 25d Put Wing (Spread / OI) | 10.81% / 316.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (7.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 33.24% | 2.31 | 1.3598 | 6.94% | 0.0721 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GNRC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $465.67 sits 42% above current price $325.92 for ETN (27 analysts)
- **[medium] `options_skew_extreme`:** ETN 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** ETN price up 2.6% with significantly lower volume (1.32M vs 2.95M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
