---
ticker: VISN
name: "Vistance Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -76.18
quant_composite_score: 11.91
market_cap: 934453048.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 56.04
s5_dtc: 9.82
s5_pc_vol: 1.0
s5_em_5d_pct: 6.74
s5_div: -0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 7d0ab33c0b24987052ba5457539e72846dfc1897e104bb0e781269bb4a6a92cb
---

# Vistance Networks, Inc. (VISN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.18 / 11.91 |
| Market Cap | $934.5M (Sweet Spot $2B-$80B: No) |
| Price | 4.59 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.164 / 1.014 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.1125 / 0.3852 / 0.292 |
| Primary 0.45d Spread / OI / DTE | 40.96% / 1 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 175.00% / 900.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 41.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-03-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 56.04% | 9.82 | 1.0 | 6.74% | -0.175 | 0.0 |

### PRO Anomalies
- **[high] `options_iv_rank_spike`:** VISN implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 256%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** VISN price up 3.5% with significantly lower volume (0 vs 5.06M average, 0.0x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** VISN shows unusual volume drop: 1.02M vs 4.77M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
