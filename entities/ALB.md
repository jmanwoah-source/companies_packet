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
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.76
s5_sv_pct: 55.72
s5_dtc: 6.73
s5_pc_vol: 1.014
s5_em_5d_pct: 6.32
s5_div: -0.086
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 9daf2b4ab571d418f1ec1cc9369d170d68a0a4a0174fd71bf8595718c13bc47a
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
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.172 / 0.645 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5153 / 0.3957 / 1.302 |
| Primary 0.45d Spread / OI / DTE | 11.06% / 367 / 52 |
| 25d Skew Norm / 5d Delta | 0.0192 / 0.0190 |
| 25d Call Wing (Spread / OI) | 13.93% / 284.0 |
| 25d Put Wing (Spread / OI) | 9.52% / 767.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (7.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.76 | 55.72% | 6.73 | 1.0145 | 6.32% | -0.0858 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $123.84 was 49% above ALB's recorded price of $82.61 (21 analysts)
- **[medium] `volume_drop_anomaly`:** ALB shows unusual volume drop: 825.01K vs 2.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `options_pc_ratio_extreme`:** ALB put/call volume ratio reached the 100th percentile of its 1-year range (5.55): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
