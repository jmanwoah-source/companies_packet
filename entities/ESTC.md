---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 41.36
quant_composite_score: 70.68
market_cap: 8462286118.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.68
s5_sv_pct: 71.58
s5_dtc: 2.63
s5_pc_vol: 0.641
s5_em_5d_pct: 7.22
s5_div: -0.03
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c6562338b88292e56907c9923636f8447ae7162dc86097916570f32e880a972d
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.36 / 70.68 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 80.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.733 / 0.359 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4872 / 0.6146 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 61.05% / 125 / 37 |
| 25d Skew Norm / 5d Delta | 0.1856 / N/A |
| 25d Call Wing (Spread / OI) | 82.76% / 166.0 |
| 25d Put Wing (Spread / OI) | 54.12% / 247.0 |
| Risk Note |  | convexity_gate: spread 61.1% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.75%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.68 | 71.58% | 2.63 | 0.6411 | 7.22% | -0.0303 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ESTC sentiment reads bullish (0.33) while the share price fell 1.5% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ESTC surged to 272% of volume, well above its 20-day avg of 23%
- **[medium] `price_sentiment_divergence`:** ESTC price up 6.6% with significantly lower volume (0 vs 2.90M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
