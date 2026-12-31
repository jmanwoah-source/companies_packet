---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 40.63
quant_composite_score: 70.32
market_cap: 2879152640.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.53
s5_sv_pct: 31.8
s5_dtc: 7.7
s5_pc_vol: 0.153
s5_em_5d_pct: 9.07
s5_div: 0.026
s5_wc_mat: 0.097
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 599b07f9cbe3bcacf469fe47be123f3fd4038471ce6036b648ea9de092989b86
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.63 / 70.32 |
| Market Cap | $2.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.556 / 0.190 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8700 / 0.4287 / 2.030 |
| Primary 0.45d Spread / OI / DTE | 52.14% / 826 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 52.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.53 | 31.8% | 7.7 | 0.1534 | 9.07% | 0.0259 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.06 was 75% above ENPH's recorded price of $21.63 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.20) while the share price fell 2.2% on Dec 30
- **[medium] `options_pc_ratio_extreme`:** ENPH put/call volume ratio fell to the 2nd percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
