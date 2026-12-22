---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 44.41
quant_composite_score: 72.2
market_cap: 272182048000.0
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
wiki_state_hash: 9fd451f606a5d07eb8cb4fa5ec90389b24a83b7a6f656edd3e7df0b65b2b800a
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.41 / 72.20 |
| Market Cap | $272.18B (Sweet Spot $2B-$80B: No) |
| Price | 201.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.581 / 0.175 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2742 / 0.2075 / 1.322 |
| Primary 0.45d Spread / OI / DTE | 21.25% / 1786 / 59 |
| 25d Skew Norm / 5d Delta | 0.0689 / -0.0450 |
| 25d Call Wing (Spread / OI) | 23.81% / 2535.0 |
| 25d Put Wing (Spread / OI) | 28.92% / 895.0 |
| Risk Note |  | convexity_gate: spread 21.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
