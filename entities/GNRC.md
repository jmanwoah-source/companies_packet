---
ticker: GNRC
name: "Generac Holdings Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -50.57
quant_composite_score: 24.71
market_cap: 14130814950.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.09
s5_sv_pct: 43.49
s5_dtc: 4.64
s5_pc_vol: 3.502
s5_em_5d_pct: 6.94
s5_div: 0.037
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: bd2fc0e4f3b9666432e4666b9c738e5e1f90fa0f588cf1816addcbcfd6bdd01c
---

# Generac Holdings Inc. (GNRC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.57 / 24.71 |
| Market Cap | $14.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 239.55 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.266 / 0.739 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5952 / 0.6125 / 0.972 |
| Primary 0.45d Spread / OI / DTE | 10.93% / 297 / 51 |
| 25d Skew Norm / 5d Delta | 0.0526 / 0.0161 |
| 25d Call Wing (Spread / OI) | 23.90% / 733.0 |
| 25d Put Wing (Spread / OI) | 18.99% / 266.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.09 | 43.49% | 4.64 | 3.5018 | 6.94% | 0.0373 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** GNRC sentiment reads bullish (0.56) while the share price fell 1.3% on Dec 29
- **[medium] `options_pc_ratio_extreme`:** GNRC put/call volume ratio reached the 98th percentile of its 1-year range (3.50): put activity is unusually heavy relative to this stock's own history.
- **[high] `mention_anomaly`:** GNRC experiencing extreme mention volume spike: 36 mentions (4.4σ above its recent baseline)
<!-- STAGE5_END -->
