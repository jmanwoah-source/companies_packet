---
ticker: EXTR
name: "Extreme Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 11.25
quant_composite_score: 55.63
market_cap: 3746814960.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.29
s5_sv_pct: 66.33
s5_dtc: 3.16
s5_pc_vol: 0.001
s5_em_5d_pct: 9.69
s5_div: -0.006
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 170be992339a3f1e41aab377540f67d9f8c87dccad48281ad0fe6ef579c9a773
---

# Extreme Networks, Inc. (EXTR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 11.25 / 55.63 |
| Market Cap | $3.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.591 / 0.495 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4884 / 0.7698 / 0.634 |
| Primary 0.45d Spread / OI / DTE | 142.86% / 18 / 28 |
| 25d Skew Norm / 5d Delta | 0.5919 / N/A |
| 25d Call Wing (Spread / OI) | 174.19% / 2.0 |
| 25d Put Wing (Spread / OI) | 167.21% / 0.0 |
| Risk Note |  | convexity_gate: spread 142.9%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.29 | 66.33% | 3.16 | 0.0011 | 9.69% | -0.0065 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on EXTR surged to 29% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** EXTR put/call volume ratio fell to the 4th percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** EXTR price up 8.7% with significantly lower volume (0 vs 1.62M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
