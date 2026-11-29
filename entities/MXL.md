---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -7.48
quant_composite_score: 46.26
market_cap: 4079530000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 33.79
s5_dtc: 1.46
s5_pc_vol: 0.197
s5_em_5d_pct: 16.7
s5_div: 0.255
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f9adf914863c16b7afd138ae2334140f7d89c0da3a9d8fe4a30d67adda2c09bf
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.48 / 46.26 |
| Market Cap | $4.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.499 / 0.563 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9717 / 1.6822 / 0.578 |
| Primary 0.45d Spread / OI / DTE | 27.96% / 77 / 48 |
| 25d Skew Norm / 5d Delta | 0.2137 / N/A |
| 25d Call Wing (Spread / OI) | 64.00% / 178.0 |
| 25d Put Wing (Spread / OI) | 14.74% / 223.0 |
| Risk Note |  | convexity_gate: spread 28.0%; OI 77 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 33.79% | 1.46 | 0.1973 | 16.7% | 0.2548 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $90.91 sits 102% above current price $44.83 for MXL (11 analysts)
- **[medium] `options_skew_extreme`:** MXL 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** MXL price up 6.6% with significantly lower volume (959.33K vs 2.40M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
