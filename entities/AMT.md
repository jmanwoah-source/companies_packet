---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -22.43
quant_composite_score: 38.79
market_cap: 91945850640.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.55
s5_sv_pct: 52.5
s5_dtc: 2.4
s5_pc_vol: 0.65
s5_em_5d_pct: 3.16
s5_div: 0.216
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 71c410497c9e0c9813a270e779396cdaae40ae20af16041582b124ce394e1450
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.43 / 38.79 |
| Market Cap | $91.95B (Sweet Spot $2B-$80B: No) |
| Price | 198.26 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.395 / 0.589 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2174 / 0.1891 / 1.149 |
| Primary 0.45d Spread / OI / DTE | 5.26% / 463 / 58 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 14.17% / 34.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.55 | 52.5% | 2.4 | 0.6502 | 3.16% | 0.216 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 22% of volume, well above its 20-day avg of 14%
- **[medium] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 4th percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** AMT price up 2.1% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
