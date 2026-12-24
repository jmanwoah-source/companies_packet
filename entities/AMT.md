---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -28.51
quant_composite_score: 35.74
market_cap: 91945850640.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.79
s5_sv_pct: 53.86
s5_dtc: 2.4
s5_pc_vol: 0.408
s5_em_5d_pct: 2.89
s5_div: 0.139
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 4fc848a65dac7321dcb7217a332e446075bdebaeec09d71676b3914598f49d0b
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.51 / 35.74 |
| Market Cap | $91.95B (Sweet Spot $2B-$80B: No) |
| Price | 198.26 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.361 / 0.611 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2088 / 0.1821 / 1.146 |
| Primary 0.45d Spread / OI / DTE | 9.30% / 822 / 57 |
| 25d Skew Norm / 5d Delta | 0.1125 / N/A |
| 25d Call Wing (Spread / OI) | 41.03% / 283.0 |
| 25d Put Wing (Spread / OI) | 12.50% / 38.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.79 | 53.86% | 2.4 | 0.4078 | 2.89% | 0.1389 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 22% of volume, well above its 20-day avg of 14%
- **[medium] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 4th percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** AMT price up 2.1% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
