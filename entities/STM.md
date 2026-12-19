---
ticker: STM
name: "STMicroelectronics N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -84.71
quant_composite_score: 7.64
market_cap: 41992347003.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 46.59
s5_dtc: 1.0
s5_pc_vol: 0.259
s5_em_5d_pct: 7.7
s5_div: -0.116
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 4f86e9ee4cc865ec623b9667d35ee91e267b15bb59bc76f6dbfadb599893e2be
---

# STMicroelectronics N.V. (STM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.71 / 7.64 |
| Market Cap | $41.99B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.134 / 1.193 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5697 / 0.9218 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 29.57% / 79 / 42 |
| 25d Skew Norm / 5d Delta | 0.4246 / 0.3164 |
| 25d Call Wing (Spread / OI) | 69.77% / 2.0 |
| 25d Put Wing (Spread / OI) | 112.64% / 12.0 |
| Risk Note |  | convexity_gate: spread 29.6%; OI 79 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (1.03%), QTUM (0.88%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[NXPI]], [[ON]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 46.59% | 1.0 | 0.2586 | 7.7% | -0.1159 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.27 was 44% above STM's recorded price of $46.48 (13 analysts)
- **[medium] `price_sentiment_divergence`:** STM price up 6.0% with significantly lower volume (0 vs 8.79M average, 0.0x), weak move that may not be sustainable
- **[high] `mentions_3std_deviation`:** STM Mentions is significantly above, 4.8 standard deviations above baseline (current: 39.00, baseline: 7.56)
<!-- STAGE5_END -->
