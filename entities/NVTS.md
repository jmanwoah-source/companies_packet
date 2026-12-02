---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -46.22
quant_composite_score: 26.89
market_cap: 1956624653.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.35
s5_sv_pct: 33.65
s5_dtc: 3.35
s5_pc_vol: 0.147
s5_em_5d_pct: 12.85
s5_div: 0.095
s5_wc_mat: 0.876
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: b674e7c5256a64464a9be8c71b3de0cfc6193498da500da06268cf8f15cfe5b4
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.22 / 26.89 |
| Market Cap | $1.96B (Sweet Spot $2B-$80B: No) |
| Price | 7.26 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.263 / 0.689 |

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
- Constituent ETFs: XSD (1.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.35 | 33.65% | 3.35 | 0.1466 | 12.85% | 0.0954 | 0.876 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.10 sits 57% above current price $8.34 for NVTS (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** NVTS put/call volume ratio fell to the 3rd percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** NVTS 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
