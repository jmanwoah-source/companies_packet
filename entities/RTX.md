---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 46.76
quant_composite_score: 73.38
market_cap: 272182048000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.77
s5_sv_pct: 38.09
s5_dtc: 4.06
s5_pc_vol: 0.814
s5_em_5d_pct: 3.3
s5_div: 0.488
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: d355f579ce78bec1b67ad4f8136eb9cc60a6736685a3227ba4913fa89c7a8f8d
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.76 / 73.38 |
| Market Cap | $272.18B (Sweet Spot $2B-$80B: No) |
| Price | 201.70 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.606 / 0.175 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2599 / 0.1940 / 1.339 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 1822 / 58 |
| 25d Skew Norm / 5d Delta | 0.0412 / -0.1794 |
| 25d Call Wing (Spread / OI) | 31.45% / 2137.0 |
| 25d Put Wing (Spread / OI) | 5.41% / 1191.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.40%), QTUM (1.48%), JEDI (0.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.77 | 38.09% | 4.06 | 0.8142 | 3.3% | 0.4885 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 99th percentile of its 1-year range (2.00): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** RTX sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 15
- **[medium] `price_sentiment_divergence`:** RTX price down 2.7% with significantly lower volume (0 vs 3.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
