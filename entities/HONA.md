---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 57.66
quant_composite_score: 78.83
market_cap: 53134534708.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.92
s5_sv_pct: 51.92
s5_dtc: 2.8
s5_pc_vol: 0.191
s5_em_5d_pct: 5.98
s5_div: -0.037
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c97c5b987631db6dd9e192d33a5d481ecddd0f4be2a49c6cd9561374e87338ce
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 57.66 / 78.83 |
| Market Cap | $53.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 167.60 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.743 / 0.184 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.92 | 51.92% | 2.8 | 0.1907 | 5.98% | -0.0369 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HONA 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_skew_extreme`:** HONA 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,861 contracts, 20% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
