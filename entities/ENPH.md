---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 51.41
quant_composite_score: 75.7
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
s5_d30: 18.22
s5_sv_pct: 42.71
s5_dtc: 4.58
s5_pc_vol: 1.052
s5_em_5d_pct: 8.45
s5_div: -0.101
s5_wc_mat: 0.097
s5_updated: "2026-12-14"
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
wiki_state_hash: 31176b8bf5dc0b7db284f164bd7d3b1c5cb72cf456713cb57c3369863637ad46
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 51.41 / 75.70 |
| Market Cap | $2.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.707 / 0.224 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7625 / 0.6662 / 1.145 |
| Primary 0.45d Spread / OI / DTE | 54.55% / 2456 / 32 |
| 25d Skew Norm / 5d Delta | 0.0388 / 0.0030 |
| 25d Call Wing (Spread / OI) | 53.52% / 1742.0 |
| 25d Put Wing (Spread / OI) | 43.48% / 1637.0 |
| Risk Note |  | convexity_gate: spread 54.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.22 | 42.71% | 4.58 | 1.0519 | 8.45% | -0.1008 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 89% above ENPH's recorded price of $20.28 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.56) while the share price fell 4.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ENPH price down 4.7% with significantly lower volume (0 vs 4.89M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
