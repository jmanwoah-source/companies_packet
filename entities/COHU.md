---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -31.35
quant_composite_score: 34.33
market_cap: 1854639609.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 53.89
s5_dtc: 5.71
s5_pc_vol: 0.072
s5_em_5d_pct: 13.13
s5_div: 0.467
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 6474f7d82daa2468164bf1ca83abfdce9303256578477b4e477548070f74ca5c
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.35 / 34.33 |
| Market Cap | $1.85B (Sweet Spot $2B-$80B: No) |
| Price | 39.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.446 / 0.721 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8053 / 1.3964 / 0.577 |
| Primary 0.45d Spread / OI / DTE | 25.29% / 15 / 45 |
| 25d Skew Norm / 5d Delta | 0.1611 / N/A |
| 25d Call Wing (Spread / OI) | 58.06% / 3.0 |
| 25d Put Wing (Spread / OI) | 52.05% / 1.0 |
| Risk Note |  | convexity_gate: spread 25.3%; OI 15 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 53.89% | 5.71 | 0.0721 | 13.13% | 0.4667 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.63 sits 76% above current price $41.26 for COHU (8 analysts)
- **[medium] `price_sentiment_divergence`:** COHU price up 3.6% with significantly lower volume (320.50K vs 1.14M average, 0.3x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** COHU shows unusual volume drop: 320.50K vs 1.14M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
