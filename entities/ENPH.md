---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 38.97
quant_composite_score: 69.49
market_cap: 2904292300.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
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
wiki_state_hash: 88a3d5b23c733000b3e736f2b9bc2be79e35b36e9bbb630acca7c5e174d747e7
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.97 / 69.49 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.95 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.542 / 0.193 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7250 / 0.4984 / 1.455 |
| Primary 0.45d Spread / OI / DTE | 34.35% / 876 / 59 |
| 25d Skew Norm / 5d Delta | -0.0938 / -0.1397 |
| 25d Call Wing (Spread / OI) | 64.71% / 2609.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 697.0 |
| Risk Note |  | convexity_gate: spread 34.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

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
