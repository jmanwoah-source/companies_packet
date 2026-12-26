---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 25.37
quant_composite_score: 62.69
market_cap: 197725299815.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.26
s5_sv_pct: 65.78
s5_dtc: 4.34
s5_pc_vol: 1.079
s5_em_5d_pct: 8.59
s5_div: 0.077
s5_wc_mat: null
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6a4badf8d6ab8b15e44676dfd0d8b67c3f3b2aae2ea66e10d414fa1ae760c2aa
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 25.37 / 62.69 |
| Market Cap | $197.73B (Sweet Spot $2B-$80B: No) |
| Price | 184.79 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.657 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6938 / 0.8492 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 5.11% / 1491 / 57 |
| 25d Skew Norm / 5d Delta | 0.0349 / -0.0309 |
| 25d Call Wing (Spread / OI) | 9.39% / 293.0 |
| 25d Put Wing (Spread / OI) | 11.70% / 1102.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 39, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.28%), SMH (1.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.26 | 65.78% | 4.34 | 1.0795 | 8.59% | 0.0769 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $264.91 was 43% above ARM's recorded price of $184.79 (40 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 35% of volume, well above its 20-day avg of 20%
- **[medium] `volume_drop_anomaly`:** ARM shows unusual volume drop: 2.02M vs 5.64M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
