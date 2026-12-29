---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -22.51
quant_composite_score: 38.74
market_cap: 94742347560.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.91
s5_sv_pct: 58.78
s5_dtc: 3.01
s5_pc_vol: 0.031
s5_em_5d_pct: 3.65
s5_div: 0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 57598b505ea29c2136fa3eb005df34e738ce4c12ce63efe9e513e4fe43efbe75
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.51 / 38.74 |
| Market Cap | $94.74B (Sweet Spot $2B-$80B: No) |
| Price | 204.29 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.277 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2460 / 0.1857 / 1.325 |
| Primary 0.45d Spread / OI / DTE | 9.88% / 544 / 52 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 15.05% / 57.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (16.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.91 | 58.78% | 3.01 | 0.0313 | 3.65% | 0.0028 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 0th percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 23% of volume, well above its 20-day avg of 15%
- **[high] `volume_drop_anomaly`:** AMT shows unusual volume drop: 613.92K vs 2.89M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
