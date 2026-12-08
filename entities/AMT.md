---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -41.71
quant_composite_score: 29.15
market_cap: 87085603920.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.87
s5_sv_pct: 58.57
s5_dtc: 2.49
s5_pc_vol: 0.692
s5_em_5d_pct: 3.65
s5_div: 0.264
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 40ac785925528222cf93af6cfed5880f9a1cc1045fae5c4adfd7bb8706599992
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -41.71 / 29.15 |
| Market Cap | $87.09B (Sweet Spot $2B-$80B: No) |
| Price | 187.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.306 / 0.684 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2382 / 0.2598 / 0.917 |
| Primary 0.45d Spread / OI / DTE | 13.64% / 3848 / 38 |
| 25d Skew Norm / 5d Delta | 0.2326 / N/A |
| 25d Call Wing (Spread / OI) | 16.51% / 853.0 |
| 25d Put Wing (Spread / OI) | 30.93% / 214.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.23%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.87 | 58.57% | 2.49 | 0.692 | 3.65% | 0.2637 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 253% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.33) while the share price fell 1.5% on Dec 7
- **[medium] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 3rd percentile of its 1-year range (0.10): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
