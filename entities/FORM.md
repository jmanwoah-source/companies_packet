---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 55.37
quant_composite_score: 77.69
market_cap: 6011165677.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 53.53
s5_dtc: 2.08
s5_pc_vol: 0.265
s5_em_5d_pct: 11.75
s5_div: -0.039
s5_wc_mat: 0.0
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
wiki_state_hash: d462705decc40830032b52afbf363b3fa668408f43444b7c0e8cb3e060a9aa85
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.37 / 77.69 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 76.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.721 / 0.191 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8046 / 0.9788 / 0.822 |
| Primary 0.45d Spread / OI / DTE | 32.56% / 234 / 31 |
| 25d Skew Norm / 5d Delta | 0.0113 / -0.0296 |
| 25d Call Wing (Spread / OI) | 45.78% / 193.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 389.0 |
| Risk Note |  | convexity_gate: spread 32.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 53.53% | 2.08 | 0.2654 | 11.75% | -0.0386 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $137.70 was 88% above FORM's recorded price of $72.98 (10 analysts)
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** FORM price down 4.8% with significantly lower volume (0 vs 1.15M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
