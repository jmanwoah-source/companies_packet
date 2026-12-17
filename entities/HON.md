---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -9.92
quant_composite_score: 45.04
market_cap: 72281576060.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.85
s5_sv_pct: 42.57
s5_dtc: 2.67
s5_pc_vol: 0.844
s5_em_5d_pct: 4.19
s5_div: 0.022
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 297512777b7baf8699c8a24431ff7cb8a667c7697428b1c14109c6c2ebe98bf9
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.92 / 45.04 |
| Market Cap | $72.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 227.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.412 / 0.496 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2972 / 0.3223 / 0.922 |
| Primary 0.45d Spread / OI / DTE | 53.06% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1295 / N/A |
| 25d Call Wing (Spread / OI) | 161.54% / 1.0 |
| 25d Put Wing (Spread / OI) | 123.53% / 0.0 |
| Risk Note |  | convexity_gate: spread 53.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.78%), GRID (0.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.85 | 42.57% | 2.67 | 0.8444 | 4.19% | 0.022 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[EMR]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.64) while the share price fell 3.1% on Dec 15
- **[medium] `sentiment_price_divergence`:** HON sentiment reads bullish (0.62) while the share price fell 3.1% on Dec 15
- **[medium] `price_sentiment_divergence`:** HON price down 3.1% with significantly lower volume (0 vs 2.47M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
