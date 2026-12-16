---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -6.65
quant_composite_score: 46.68
market_cap: 278038617600.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 7.64
s5_sv_pct: 35.31
s5_dtc: 4.06
s5_pc_vol: 0.167
s5_em_5d_pct: 3.71
s5_div: -0.056
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: bcbc74b945b265b93e6c6a3e6b1ad592164b2df115f8f1fe41da62dfc60255fa
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -6.65 / 46.68 |
| Market Cap | $278.04B (Sweet Spot $2B-$80B: No) |
| Price | 206.04 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.360 / 0.417 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2689 / 0.2038 / 1.319 |
| Primary 0.45d Spread / OI / DTE | 11.76% / 2760 / 30 |
| 25d Skew Norm / 5d Delta | 0.0885 / 0.0271 |
| 25d Call Wing (Spread / OI) | 20.21% / 4034.0 |
| 25d Put Wing (Spread / OI) | 17.60% / 1612.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.46%), QTUM (1.64%), JEDI (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.64 | 35.31% | 4.06 | 0.1674 | 3.71% | -0.0555 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** RTX sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 15
- **[medium] `price_sentiment_divergence`:** RTX price down 2.7% with significantly lower volume (0 vs 3.74M average, 0.0x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** RTX: Defense Backlog up 59.2% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
