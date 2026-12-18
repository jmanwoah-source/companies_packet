---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -23.04
quant_composite_score: 38.48
market_cap: 278038617600.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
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
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: cff0d68cdc59f97dcd330d11f20eff53cd235d3b19d22a76a1ae6ad4484bc0e6
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.04 / 38.48 |
| Market Cap | $278.04B (Sweet Spot $2B-$80B: No) |
| Price | 206.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.284 / 0.484 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2779 / 0.2044 / 1.360 |
| Primary 0.45d Spread / OI / DTE | 51.97% / 7 / 42 |
| 25d Skew Norm / 5d Delta | 0.2206 / 0.1336 |
| 25d Call Wing (Spread / OI) | 67.86% / 99.0 |
| 25d Put Wing (Spread / OI) | 92.68% / 5.0 |
| Risk Note |  | convexity_gate: spread 52.0%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 39, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.46%), QTUM (1.64%), JEDI (0.70%)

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
