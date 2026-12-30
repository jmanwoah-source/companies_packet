---
ticker: VISN
name: "Vistance Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -73.22
quant_composite_score: 13.39
market_cap: 934453048.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 56.07
s5_dtc: 9.82
s5_pc_vol: 0.065
s5_em_5d_pct: 36.01
s5_div: -0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 007766425765d8e028c11d2bbfb2275957ebd405987a61b9d88ce019d130f2f8
---

# Vistance Networks, Inc. (VISN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.22 / 13.39 |
| Market Cap | $934.5M (Sweet Spot $2B-$80B: No) |
| Price | 4.59 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.124 / 0.918 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 44.44% / 492.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 56.07% | 9.82 | 0.0649 | 36.01% | -0.175 | 0.0 |

### PRO Anomalies
- **[high] `options_iv_rank_spike`:** VISN implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 256%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** VISN price up 3.5% with significantly lower volume (0 vs 5.06M average, 0.0x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** VISN shows unusual volume drop: 1.02M vs 4.77M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
