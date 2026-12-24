---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 38.96
quant_composite_score: 69.48
market_cap: 272182048000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 57.26
s5_dtc: 4.06
s5_pc_vol: 0.586
s5_em_5d_pct: 3.16
s5_div: 0.417
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d033ce38421b4e6225ade18d5e01b97897ecc3512a0b60c5c0e2b3cc9a5eda4c
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.96 / 69.48 |
| Market Cap | $272.18B (Sweet Spot $2B-$80B: No) |
| Price | 201.70 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.531 / 0.181 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2534 / 0.1968 / 1.288 |
| Primary 0.45d Spread / OI / DTE | 7.55% / 2772 / 57 |
| 25d Skew Norm / 5d Delta | 0.1018 / -0.1188 |
| 25d Call Wing (Spread / OI) | 9.90% / 2155.0 |
| 25d Put Wing (Spread / OI) | 11.18% / 1210.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.40%), QTUM (1.48%), JEDI (0.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 57.26% | 4.06 | 0.586 | 3.16% | 0.4169 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 21% of volume, well above its 20-day avg of 13%
- **[high] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 99th percentile of its 1-year range (2.00): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** RTX sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 15
<!-- STAGE5_END -->
