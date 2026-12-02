---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 36.53
quant_composite_score: 68.26
market_cap: 56272160000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.92
s5_sv_pct: 39.6
s5_dtc: 2.93
s5_pc_vol: 0.507
s5_em_5d_pct: 8.39
s5_div: 0.248
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 362c9b30fbc2e07144d68bbd6e42fc36f3613f955b83ff473521586858047cfa
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 36.53 / 68.26 |
| Market Cap | $56.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.76 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.693 / 0.367 |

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

- Earnings: 2026-11-23 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.13%), QTUM (1.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.92 | 39.6% | 2.93 | 0.5073 | 8.39% | 0.2479 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.77 sits 38% above current price $46.67 for HPE (21 analysts)
- **[medium] `analyst_rating_acceleration`:** 3 analyst rating actions on HPE in the last 7 days (reiterating only)
- **[medium] `options_skew_extreme`:** HPE 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
