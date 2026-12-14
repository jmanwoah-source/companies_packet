---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.88
quant_composite_score: 9.56
market_cap: 13386838098.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 57.48
s5_dtc: 2.85
s5_pc_vol: 1.34
s5_em_5d_pct: 11.62
s5_div: 0.33
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 53c3436a2a38a638cf8af31144e571bfcf92e9fe517ee0f6e2e2f3bed12f30f6
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.88 / 9.56 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.169 / 1.124 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8771 / 4.0872 / 0.215 |
| Primary 0.45d Spread / OI / DTE | 87.00% / 82 / 32 |
| 25d Skew Norm / 5d Delta | -0.5059 / -0.7250 |
| 25d Call Wing (Spread / OI) | 169.49% / 0.0 |
| 25d Put Wing (Spread / OI) | 168.93% / 0.0 |
| Risk Note |  | convexity_gate: spread 87.0%; OI 82 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 57.48% | 2.85 | 1.3402 | 11.62% | 0.3302 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 57% above SITM's recorded price of $147.71 (12 analysts)
- **[medium] `price_sentiment_divergence`:** SITM price down 4.1% with lower than average volume (1.18M vs 1.97M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
