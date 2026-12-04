---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 72.86
quant_composite_score: 86.43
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
s5_d30: 17.43
s5_sv_pct: 57.71
s5_dtc: 2.8
s5_pc_vol: 0.189
s5_em_5d_pct: 5.23
s5_div: -0.017
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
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
wiki_state_hash: ac3af74ca0deaa023af4e6d9b27c58ecff9826c6288c0f4ab8ea1243fd083893
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 72.86 / 86.43 |
| Market Cap | $53.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 167.60 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.949 / 0.162 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.43 | 57.71% | 2.8 | 0.1888 | 5.23% | -0.017 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,889 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** HONA sentiment reads bullish (0.50) while the share price fell 2.3% on Dec 2
- **[medium] `options_pc_ratio_extreme`:** HONA put/call volume ratio fell to the 4th percentile of its 1-year range (0.04): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
