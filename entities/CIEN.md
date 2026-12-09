---
ticker: CIEN
name: "Ciena Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 60.95
quant_composite_score: 80.48
market_cap: 39424188035.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.82
s5_sv_pct: 40.3
s5_dtc: 1.28
s5_pc_vol: 1.641
s5_em_5d_pct: 13.54
s5_div: -0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a2300ea8eda1e006aa105eeea4ae4ba083a4084d4f46d84c46281842eac773ac
---

# Ciena Corporation (CIEN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.95 / 80.48 |
| Market Cap | $39.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 278.01 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.880 / 0.278 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8449 / 0.9904 / 0.853 |
| Primary 0.45d Spread / OI / DTE | 43.05% / 192 / 37 |
| 25d Skew Norm / 5d Delta | 0.0370 / -0.1108 |
| 25d Call Wing (Spread / OI) | 59.07% / 177.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 517.0 |
| Risk Note |  | convexity_gate: spread 43.0% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[NOK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.82 | 40.3% | 1.28 | 1.6406 | 13.54% | -0.0195 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NOK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.34 was 80% above CIEN's recorded price of $263.74 (20 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CIEN surged to 127% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** CIEN price down 2.5% with significantly lower volume (0 vs 2.80M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
