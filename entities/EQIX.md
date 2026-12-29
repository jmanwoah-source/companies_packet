---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -44.79
quant_composite_score: 27.61
market_cap: 106210486368.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.39
s5_sv_pct: 54.78
s5_dtc: 3.08
s5_pc_vol: 0.905
s5_em_5d_pct: 3.51
s5_div: 0.308
s5_wc_mat: 0.136
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 46bc3dc35da17156ed4019bcbf7c325cd47a4e90f91b979b6abb007075d8f146
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.79 / 27.61 |
| Market Cap | $106.21B (Sweet Spot $2B-$80B: No) |
| Price | 1072.96 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.184 / 0.594 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3047 / 0.2560 / 1.190 |
| Primary 0.45d Spread / OI / DTE | 16.71% / 252 / 52 |
| 25d Skew Norm / 5d Delta | 0.1290 / 0.0001 |
| 25d Call Wing (Spread / OI) | 46.33% / 71.0 |
| 25d Put Wing (Spread / OI) | 24.71% / 30.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.12%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.39 | 54.78% | 3.08 | 0.9046 | 3.51% | 0.3077 | 0.136 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 28% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `volume_drop_anomaly`:** EQIX shows unusual volume drop: 225.46K vs 535.14K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
