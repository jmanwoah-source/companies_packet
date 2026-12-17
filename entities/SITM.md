---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.49
quant_composite_score: 5.25
market_cap: 13386838098.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.73
s5_sv_pct: 57.32
s5_dtc: 2.85
s5_pc_vol: 0.3
s5_em_5d_pct: 11.89
s5_div: 0.5
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e6bf4031c7b2b7cc42f6a256e9be0cb301f2e90452c8e534fe9847f49c11f6bb
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.49 / 5.25 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.077 / 1.306 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6578 / 1.3297 / 0.495 |
| Primary 0.45d Spread / OI / DTE | 93.84% / 52 / 29 |
| 25d Skew Norm / 5d Delta | 0.2635 / 0.1283 |
| 25d Call Wing (Spread / OI) | 55.56% / 66.0 |
| 25d Put Wing (Spread / OI) | 105.88% / 9.0 |
| Risk Note |  | convexity_gate: spread 93.8%; OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.73 | 57.32% | 2.85 | 0.3001 | 11.89% | 0.5005 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 50% above SITM's recorded price of $155.24 (12 analysts)
- **[medium] `options_skew_extreme`:** SITM 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SITM price up 11.5% with lower than average volume (1.17M vs 1.64M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
