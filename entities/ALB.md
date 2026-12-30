---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -50.49
quant_composite_score: 24.76
market_cap: 9760594611.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.49
s5_sv_pct: 53.51
s5_dtc: 6.73
s5_pc_vol: 0.987
s5_em_5d_pct: 6.32
s5_div: 0.021
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 8d6fde331a78afd7c955ffa5ccb4966a68f5e83f4170dd92491a37f7bb5a73db
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.49 / 24.76 |
| Market Cap | $9.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.172 / 0.645 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5324 / 0.3963 / 1.344 |
| Primary 0.45d Spread / OI / DTE | 17.75% / 369 / 51 |
| 25d Skew Norm / 5d Delta | 0.0051 / 0.0049 |
| 25d Call Wing (Spread / OI) | 20.77% / 286.0 |
| 25d Put Wing (Spread / OI) | 13.46% / 147.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (7.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.49 | 53.51% | 6.73 | 0.9871 | 6.32% | 0.0211 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $123.84 was 51% above ALB's recorded price of $81.61 (21 analysts)
- **[medium] `volume_drop_anomaly`:** ALB shows unusual volume drop: 825.01K vs 2.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `options_pc_ratio_extreme`:** ALB put/call volume ratio reached the 100th percentile of its 1-year range (5.55): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
