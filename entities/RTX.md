---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 42.0
quant_composite_score: 71.0
market_cap: 272182048000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.28
s5_sv_pct: 31.94
s5_dtc: 4.06
s5_pc_vol: 1.024
s5_em_5d_pct: 3.51
s5_div: 0.295
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
- signal/sympathy_lag
wiki_state_hash: 68bec8ae6f1279610484e6a9a8b4a9ce2ac2de22525be15fc3a010408b2af0c5
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.00 / 71.00 |
| Market Cap | $272.18B (Sweet Spot $2B-$80B: No) |
| Price | 201.70 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.555 / 0.175 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2687 / 0.2087 / 1.288 |
| Primary 0.45d Spread / OI / DTE | 14.33% / 1760 / 60 |
| 25d Skew Norm / 5d Delta | 0.0424 / -0.0461 |
| 25d Call Wing (Spread / OI) | 8.22% / 2367.0 |
| 25d Put Wing (Spread / OI) | 15.95% / 894.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.40%), QTUM (1.48%), JEDI (0.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.28 | 31.94% | 4.06 | 1.024 | 3.51% | 0.295 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BA]]

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 99th percentile of its 1-year range (2.00): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** RTX sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 15
- **[medium] `price_sentiment_divergence`:** RTX price down 2.7% with significantly lower volume (0 vs 3.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
