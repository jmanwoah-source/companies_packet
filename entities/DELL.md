---
ticker: DELL
name: "Dell Technologies Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -7.57
quant_composite_score: 46.21
market_cap: 201527197512.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.45
s5_sv_pct: 50.19
s5_dtc: 1.19
s5_pc_vol: 0.728
s5_em_5d_pct: 9.69
s5_div: -0.141
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b9dabb0706d7521aac88fb257343657c7446febf7c998a6da880e500ea4372e7
---

# Dell Technologies Inc. (DELL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.57 / 46.21 |
| Market Cap | $201.53B (Sweet Spot $2B-$80B: No) |
| Price | 316.96 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.513 / 0.578 |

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

- Earnings: 2026-11-24 (days: -8, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HPE]], [[NTAP]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.45 | 50.19% | 1.19 | 0.7279 | 9.69% | -0.1408 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HPE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $476.16 sits 34% above current price $353.01 for DELL (25 analysts)
- **[high] `analyst_rating_acceleration`:** 6 analyst rating actions on DELL in the last 7 days (reiterating only)
- **[medium] `options_skew_extreme`:** DELL 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
