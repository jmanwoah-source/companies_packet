---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -60.06
quant_composite_score: 19.97
market_cap: 36548834135.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 56.41
s5_dtc: 2.19
s5_pc_vol: 0.569
s5_em_5d_pct: 4.33
s5_div: 0.194
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 1364ecfd02b7a69b942e76a807195c0a4b44effd02849df6902ebaeea50fdd12
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.06 / 19.97 |
| Market Cap | $36.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.304 / 0.893 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2670 / 0.3147 / 0.849 |
| Primary 0.45d Spread / OI / DTE | 20.22% / 317 / 39 |
| 25d Skew Norm / 5d Delta | 0.2772 / 0.1162 |
| 25d Call Wing (Spread / OI) | 77.78% / 384.0 |
| 25d Put Wing (Spread / OI) | 58.06% / 396.0 |
| Risk Note |  | convexity_gate: spread 20.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 56.41% | 2.19 | 0.5694 | 4.33% | 0.1944 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,516 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_skew_extreme`:** CCI 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 29% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
