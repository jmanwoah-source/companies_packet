---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 57.22
quant_composite_score: 78.61
market_cap: 8138846254.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 77.5
s5_dtc: 1.51
s5_pc_vol: 0.707
s5_em_5d_pct: 7.7
s5_div: 0.018
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b63e4fce940e52e226ea3a39f1094a749e8d5b6e0b516e54bd65116d9502bd79
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.22 / 78.61 |
| Market Cap | $8.14B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.831 / 0.278 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5650 / 0.6377 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 87.06% / 266 / 35 |
| 25d Skew Norm / 5d Delta | -0.0296 / N/A |
| 25d Call Wing (Spread / OI) | 143.86% / 470.0 |
| 25d Put Wing (Spread / OI) | 113.92% / 310.0 |
| Risk Note |  | convexity_gate: spread 87.1% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.84%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 77.5% | 1.51 | 0.7072 | 7.7% | 0.0181 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MDB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 was 29% above ESTC's recorded price of $78.86 (26 analysts)
- **[medium] `sentiment_price_divergence`:** ESTC sentiment reads bullish (0.09) while the share price fell 5.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ESTC price down 5.7% with significantly lower volume (0 vs 2.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
