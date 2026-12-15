---
ticker: LASR
name: "nLIGHT, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.72
quant_composite_score: 84.86
market_cap: 2294423540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.55
s5_sv_pct: 41.79
s5_dtc: 2.65
s5_pc_vol: 0.358
s5_em_5d_pct: 9.35
s5_div: 0.195
s5_wc_mat: 0.056
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6d38290637b9739d2d66d91ff179a9bff1cca8ff3d9e5f2ee134e8d1a239a7fe
---

# nLIGHT, Inc. (LASR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.72 / 84.86 |
| Market Cap | $2.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.796 / 0.064 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6515 / 1.0730 / 0.607 |
| Primary 0.45d Spread / OI / DTE | 40.82% / 40 / 31 |
| 25d Skew Norm / 5d Delta | -0.0370 / -0.0923 |
| 25d Call Wing (Spread / OI) | 48.89% / 98.0 |
| 25d Put Wing (Spread / OI) | 69.23% / 119.0 |
| Risk Note |  | convexity_gate: spread 40.8%; OI 40 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.55 | 41.79% | 2.65 | 0.3583 | 9.35% | 0.1947 | 0.056 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $57.00 was 48% above LASR's recorded price of $38.37 (8 analysts)
- **[medium] `options_skew_extreme`:** LASR 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** LASR price down 2.6% with lower than average volume (395.44K vs 628.40K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
