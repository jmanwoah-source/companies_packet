---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 46.73
quant_composite_score: 73.36
market_cap: 2683327920.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 36.02
s5_sv_pct: 36.68
s5_dtc: 4.58
s5_pc_vol: 0.652
s5_em_5d_pct: 8.8
s5_div: 0.037
s5_wc_mat: 0.097
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 63b718f900ff63e1fbeba5fefe46099ef840486a37c812d6fd87277796111eba
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.73 / 73.36 |
| Market Cap | $2.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.660 / 0.230 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6840 / 0.6571 / 1.041 |
| Primary 0.45d Spread / OI / DTE | 71.17% / 36 / 42 |
| 25d Skew Norm / 5d Delta | -0.2923 / N/A |
| 25d Call Wing (Spread / OI) | 177.01% / 15.0 |
| 25d Put Wing (Spread / OI) | 130.56% / 1.0 |
| Risk Note |  | convexity_gate: spread 71.2%; OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 36.02 | 36.68% | 4.58 | 0.6525 | 8.8% | 0.0366 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.06 was 76% above ENPH's recorded price of $21.55 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.8% with significantly lower volume (0 vs 3.98M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.5% with significantly lower volume (0 vs 3.91M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
