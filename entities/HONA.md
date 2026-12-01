---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 66.38
quant_composite_score: 83.19
market_cap: 53134534708.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.15
s5_sv_pct: 40.12
s5_dtc: 2.8
s5_pc_vol: 1.023
s5_em_5d_pct: 5.84
s5_div: 0.024
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: b3e4c766a169d26e308eabd43fbf4e0edaad37211b8edf2d7d87b0a1fc9fda63
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 66.38 / 83.19 |
| Market Cap | $53.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 167.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.211 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3957 / 0.4685 / 0.845 |
| Primary 0.45d Spread / OI / DTE | 19.11% / 73 / 45 |
| 25d Skew Norm / 5d Delta | 0.0826 / N/A |
| 25d Call Wing (Spread / OI) | 33.33% / 203.0 |
| 25d Put Wing (Spread / OI) | 20.90% / 169.0 |
| Risk Note |  | convexity_gate: spread 19.1%; OI 73 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.15 | 40.12% | 2.8 | 1.0232 | 5.84% | 0.0239 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HONA 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_skew_extreme`:** HONA 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,861 contracts, 20% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
