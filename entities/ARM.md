---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 54.8
quant_composite_score: 77.4
market_cap: 182538680025.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.98
s5_sv_pct: 42.61
s5_dtc: 2.58
s5_pc_vol: 0.871
s5_em_5d_pct: 11.13
s5_div: 0.305
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/emerging_edge
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 85f8c1075ab13eb6838c369cf0890f8bac7471f3e2890cbd320fb075c2b4001b
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 54.80 / 77.40 |
| Market Cap | $182.54B (Sweet Spot $2B-$80B: No) |
| Price | 171.55 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.840 / 0.317 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6997 / 1.2277 / 0.570 |
| Primary 0.45d Spread / OI / DTE | 4.04% / 1350 / 45 |
| 25d Skew Norm / 5d Delta | 0.0456 / N/A |
| 25d Call Wing (Spread / OI) | 7.08% / 1884.0 |
| 25d Put Wing (Spread / OI) | 6.99% / 1720.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (0.91%), QTUM (0.79%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.98 | 42.61% | 2.58 | 0.8711 | 11.13% | 0.3047 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.42 sits 56% above current price $171.32 for ARM (41 analysts)
- **[medium] `options_skew_extreme`:** ARM 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_anomaly`:** ARM showing significant sentiment anomaly: 1.00 (2.8σ above its recent baseline)
<!-- STAGE5_END -->
