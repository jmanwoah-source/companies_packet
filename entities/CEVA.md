---
ticker: CEVA
name: "CEVA, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.5
quant_composite_score: 11.75
market_cap: 785926399.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.94
s5_sv_pct: 31.22
s5_dtc: 4.82
s5_pc_vol: 0.167
s5_em_5d_pct: 10.03
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 427f521bf5f2eb11bf1ed1007d07e1a6b101d81dd1b306ba2137c9f5d98b4710
---

# CEVA, Inc. (CEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.50 / 11.75 |
| Market Cap | $785.9M (Sweet Spot $2B-$80B: No) |
| Price | 27.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.121 / 0.978 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7193 / 0.7350 / 0.979 |
| Primary 0.45d Spread / OI / DTE | 94.44% / 136 / 58 |
| 25d Skew Norm / 5d Delta | -0.0178 / N/A |
| 25d Call Wing (Spread / OI) | 148.94% / 9.0 |
| 25d Put Wing (Spread / OI) | 103.23% / 0.0 |
| Risk Note |  | convexity_gate: spread 94.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ARM]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.94 | 31.22% | 4.82 | 0.1667 | 10.03% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ARM]], [[RMBS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $37.11 was 45% above CEVA's recorded price of $25.48 (9 analysts)
- **[medium] `price_sentiment_divergence`:** CEVA price down 6.0% with significantly lower volume (0 vs 374.45K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** CEVA sentiment reads bullish (0.50) while the share price fell 1.6% on Dec 21
<!-- STAGE5_END -->
