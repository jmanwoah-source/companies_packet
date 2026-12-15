---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 0.92
quant_composite_score: 50.46
market_cap: 72281576060.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 41.42
s5_sv_pct: 55.62
s5_dtc: 2.67
s5_pc_vol: 0.196
s5_em_5d_pct: 4.13
s5_div: 0.145
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: fbf983e01157caadcaca86e4809b8d37577ad2109e94ba3c5b73f2f62fca69ee
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.92 / 50.46 |
| Market Cap | $72.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 227.76 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.478 / 0.470 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2867 / 0.3105 / 0.923 |
| Primary 0.45d Spread / OI / DTE | 13.11% / 637 / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 82.76% / 1402.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.78%), GRID (0.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EMR]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 41.42 | 55.62% | 2.67 | 0.1961 | 4.13% | 0.1452 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.38) while the share price fell 1.6% on Dec 14
- **[medium] `options_skew_extreme`:** HON 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_skew_extreme`:** HON 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
