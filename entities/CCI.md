---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -48.11
quant_composite_score: 25.95
market_cap: 36425444590.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.35
s5_sv_pct: 58.36
s5_dtc: 2.86
s5_pc_vol: 0.008
s5_em_5d_pct: 4.47
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 767e244d076f8cebe6a1f01c1fc3f29e751ce342e50ef54f2357142cd9616ae8
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.11 / 25.95 |
| Market Cap | $36.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.323 / 0.769 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3212 / 0.3177 / 1.011 |
| Primary 0.45d Spread / OI / DTE | 24.49% / 382 / 31 |
| 25d Skew Norm / 5d Delta | -0.0940 / -0.2928 |
| 25d Call Wing (Spread / OI) | 56.41% / 405.0 |
| 25d Put Wing (Spread / OI) | 20.69% / 1255.0 |
| Risk Note |  | convexity_gate: spread 24.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.35 | 58.36% | 2.86 | 0.0083 | 4.47% | None | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** CCI put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,542 contracts, 32% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** CCI 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
