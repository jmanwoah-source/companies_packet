---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 56.06
quant_composite_score: 78.03
market_cap: 2683327920.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 64.0
s5_sv_pct: 43.87
s5_dtc: 4.58
s5_pc_vol: 0.396
s5_em_5d_pct: 9.07
s5_div: -0.131
s5_wc_mat: 0.097
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 39a89bf7977611b1c5912a896f05c0079eeb0e3ef484671d484def415deed0e6
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 56.06 / 78.03 |
| Market Cap | $2.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.28 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.752 / 0.213 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 30 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 64.0 | 43.87% | 4.58 | 0.3956 | 9.07% | -0.1307 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.26 was 94% above ENPH's recorded price of $19.69 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.43) while the share price fell 1.5% on Dec 15
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.75) while the share price fell 1.4% on Dec 14
<!-- STAGE5_END -->
