---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -67.78
quant_composite_score: 16.11
market_cap: 36425444590.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.34
s5_sv_pct: 62.68
s5_dtc: 2.86
s5_pc_vol: 0.146
s5_em_5d_pct: 4.33
s5_div: 0.35
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: eb03c0ad73039321185dfe64392b90799c0e80e0e77e55c4d4cc377b84f60f97
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.78 / 16.11 |
| Market Cap | $36.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.275 / 0.977 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2696 / 0.3223 / 0.836 |
| Primary 0.45d Spread / OI / DTE | 21.05% / 378 / 32 |
| 25d Skew Norm / 5d Delta | 0.1855 / -0.1043 |
| 25d Call Wing (Spread / OI) | 34.78% / 3288.0 |
| 25d Put Wing (Spread / OI) | 27.27% / 393.0 |
| Risk Note |  | convexity_gate: spread 21.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.34 | 62.68% | 2.86 | 0.1464 | 4.33% | 0.35 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** CCI 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** CCI sentiment reads bullish (1.00) while the share price fell 0.7% on Dec 11
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 32% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
