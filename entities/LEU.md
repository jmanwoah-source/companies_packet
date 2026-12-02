---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.7
quant_composite_score: 22.65
market_cap: 1699988656.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 38.5
s5_dtc: 6.13
s5_pc_vol: 0.25
s5_em_5d_pct: 11.75
s5_div: 0.031
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 2ee7c5ed7c3911755b178b5cd7227987b9c0ef1d19764704a680b4816ed1daa9
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.70 / 22.65 |
| Market Cap | $1.70B (Sweet Spot $2B-$80B: No) |
| Price | 85.43 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.244 / 0.766 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (2.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 38.5% | 6.13 | 0.2504 | 11.75% | 0.0313 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $177.90 sits 93% above current price $91.72 for LEU (20 analysts)
- **[medium] `sentiment_price_divergence`:** LEU sentiment reads bearish (-0.25) while the share price rose 3.8% on Dec 1
- **[medium] `options_pc_ratio_extreme`:** LEU put/call volume ratio fell to the 4th percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
