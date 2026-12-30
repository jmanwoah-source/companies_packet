---
ticker: EXTR
name: "Extreme Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 23.2
quant_composite_score: 61.6
market_cap: 4327991090.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.66
s5_sv_pct: 54.52
s5_dtc: 2.79
s5_pc_vol: 0.108
s5_em_5d_pct: 8.18
s5_div: -0.19
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 3b42e92c4b0aae8efde83ae0a0c1d4d590382a7371d34af1a9c8a1dbaf85a539
---

# Extreme Networks, Inc. (EXTR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 23.20 / 61.60 |
| Market Cap | $4.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.620 / 0.419 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6244 / 0.5824 / 1.072 |
| Primary 0.45d Spread / OI / DTE | 86.32% / 11 / 51 |
| 25d Skew Norm / 5d Delta | -0.1035 / -0.0154 |
| 25d Call Wing (Spread / OI) | 75.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 182.22% / 0.0 |
| Risk Note |  | convexity_gate: spread 86.3%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.66 | 54.52% | 2.79 | 0.108 | 8.18% | -0.1897 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EXTR price up 4.1% with significantly lower volume (0 vs 1.75M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** EXTR put/call volume ratio fell to the 4th percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** EXTR shows unusual volume drop: 852.51K vs 1.89M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
