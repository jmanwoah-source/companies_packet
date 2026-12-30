---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -19.48
quant_composite_score: 40.26
market_cap: 94742347560.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 11.96
s5_sv_pct: 62.89
s5_dtc: 3.01
s5_pc_vol: 0.581
s5_em_5d_pct: 2.89
s5_div: -0.012
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 66df5b8f0f673b8028d31cddea6475f30ddcd0c122a8cf00b53eb395219b8f29
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.48 / 40.26 |
| Market Cap | $94.74B (Sweet Spot $2B-$80B: No) |
| Price | 204.29 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.315 / 0.482 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2520 / 0.2020 / 1.248 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 591 / 51 |
| 25d Skew Norm / 5d Delta | -0.0179 / -0.1304 |
| 25d Call Wing (Spread / OI) | 33.33% / 1015.0 |
| 25d Put Wing (Spread / OI) | 22.73% / 53.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (16.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.96 | 62.89% | 3.01 | 0.581 | 2.89% | -0.0119 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 24% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.29) while the share price fell 1.7% on Dec 29
- **[high] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 0th percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
