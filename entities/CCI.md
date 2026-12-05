---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -39.43
quant_composite_score: 30.28
market_cap: 36548834135.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.22
s5_sv_pct: 65.36
s5_dtc: 2.19
s5_pc_vol: 0.723
s5_em_5d_pct: 4.47
s5_div: 0.356
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 76b4849d889ef26645152f229302311dcf219a9cbbe6bd07dcc6773186f4313a
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.43 / 30.28 |
| Market Cap | $36.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.90 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.316 / 0.671 |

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

- Earnings: 2027-02-03 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.22 | 65.36% | 2.19 | 0.7225 | 4.47% | 0.3565 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,516 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** CCI 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 29% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
