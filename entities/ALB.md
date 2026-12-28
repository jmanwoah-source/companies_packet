---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.16
quant_composite_score: 22.92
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
s5_d30: 13.56
s5_sv_pct: 63.26
s5_dtc: 6.73
s5_pc_vol: 0.731
s5_em_5d_pct: 6.19
s5_div: -0.093
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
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
wiki_state_hash: 1a7c914284eba7f4b8d6d0fb4ce301e8448d5db67d2f34bea6497599c480b5a8
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.16 / 22.92 |
| Market Cap | $9.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.172 / 0.688 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5144 / 0.4006 / 1.284 |
| Primary 0.45d Spread / OI / DTE | 10.91% / 349 / 53 |
| 25d Skew Norm / 5d Delta | 0.0101 / 0.0456 |
| 25d Call Wing (Spread / OI) | 16.15% / 278.0 |
| 25d Put Wing (Spread / OI) | 8.40% / 770.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (7.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 63.26% | 6.73 | 0.7314 | 6.19% | -0.093 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $123.84 was 49% above ALB's recorded price of $82.71 (21 analysts)
- **[medium] `volume_drop_anomaly`:** ALB shows unusual volume drop: 825.01K vs 2.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `options_pc_ratio_extreme`:** ALB put/call volume ratio reached the 100th percentile of its 1-year range (5.55): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
