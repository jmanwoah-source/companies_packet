---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -2.39
quant_composite_score: 48.8
market_cap: 87744148800.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.56
s5_sv_pct: 47.73
s5_dtc: 2.4
s5_pc_vol: 0.25
s5_em_5d_pct: 3.71
s5_div: -0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: aede90f596ceb6316afc32b46478614f698a7c2b36a17b8227a20217de5a7fdd
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.39 / 48.80 |
| Market Cap | $87.74B (Sweet Spot $2B-$80B: No) |
| Price | 189.20 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.599 / 0.619 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2494 / 0.2775 / 0.899 |
| Primary 0.45d Spread / OI / DTE | 18.67% / 2001 / 30 |
| 25d Skew Norm / 5d Delta | 0.1099 / -0.0565 |
| 25d Call Wing (Spread / OI) | 50.00% / 4011.0 |
| 25d Put Wing (Spread / OI) | 37.36% / 282.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (16.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.56 | 47.73% | 2.4 | 0.2497 | 3.71% | -0.0153 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CCI]], [[SBAC]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** AMT 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.43) while the share price fell 1.4% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 206% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
