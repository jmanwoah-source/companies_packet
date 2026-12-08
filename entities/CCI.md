---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -73.87
quant_composite_score: 13.06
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
s5_d30: 5.02
s5_sv_pct: 41.76
s5_dtc: 2.19
s5_pc_vol: 1.1
s5_em_5d_pct: 4.19
s5_div: 0.397
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c1371d4a6e4189ab1e18e7ef86af3b78255757da3b6e7cc28085325c7a52c736
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.87 / 13.06 |
| Market Cap | $36.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.205 / 1.010 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2719 / 0.3147 / 0.864 |
| Primary 0.45d Spread / OI / DTE | 38.96% / 312 / 38 |
| 25d Skew Norm / 5d Delta | 0.2144 / N/A |
| 25d Call Wing (Spread / OI) | 33.33% / 1839.0 |
| 25d Put Wing (Spread / OI) | 45.16% / 396.0 |
| Risk Note |  | convexity_gate: spread 39.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.02 | 41.76% | 2.19 | 1.1 | 4.19% | 0.3967 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 136% of volume, well above its 20-day avg of 19%
- **[medium] `sentiment_price_divergence`:** CCI sentiment reads bullish (0.40) while the share price fell 1.1% on Dec 7
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,524 contracts, 33% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
