---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -24.53
quant_composite_score: 37.73
market_cap: 278038617600.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.34
s5_sv_pct: 31.17
s5_dtc: 4.06
s5_pc_vol: 1.996
s5_em_5d_pct: 3.65
s5_div: -0.099
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: cae3ad7f47c7900af5f81add57d286308cc598de65d390ad392cb0ef44dee635
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -24.53 / 37.73 |
| Market Cap | $278.04B (Sweet Spot $2B-$80B: No) |
| Price | 206.04 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2968 / 0.2046 / 1.451 |
| Primary 0.45d Spread / OI / DTE | 13.43% / 1 / 43 |
| 25d Skew Norm / 5d Delta | 0.1139 / 0.0525 |
| 25d Call Wing (Spread / OI) | 30.51% / 30.0 |
| 25d Put Wing (Spread / OI) | 24.82% / 3.0 |
| Risk Note |  | convexity_gate: OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.46%), QTUM (1.64%), JEDI (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.34 | 31.17% | 4.06 | 1.9965 | 3.65% | -0.0989 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BA]]

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 99th percentile of its 1-year range (2.00): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** RTX sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 15
- **[medium] `price_sentiment_divergence`:** RTX price down 2.7% with significantly lower volume (0 vs 3.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
