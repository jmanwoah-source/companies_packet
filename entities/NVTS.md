---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -57.1
quant_composite_score: 21.45
market_cap: 1910808374.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.64
s5_sv_pct: 37.8
s5_dtc: 6.08
s5_pc_vol: 0.133
s5_em_5d_pct: 11.68
s5_div: 0.412
s5_wc_mat: 0.876
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 79fd01cefb8ca1114eb6fde6e63138b4c4b46ececdb1335dcb421318e5bb04ea
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.10 / 21.45 |
| Market Cap | $1.91B (Sweet Spot $2B-$80B: No) |
| Price | 7.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.270 / 0.822 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8700 / 0.9128 / 0.953 |
| Primary 0.45d Spread / OI / DTE | 35.76% / 196 / 51 |
| 25d Skew Norm / 5d Delta | -0.0515 / -0.1147 |
| 25d Call Wing (Spread / OI) | 30.77% / 1219.0 |
| 25d Put Wing (Spread / OI) | 25.53% / 919.0 |
| Risk Note |  | convexity_gate: spread 35.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.53%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.64 | 37.8% | 6.08 | 0.1329 | 11.68% | 0.4124 | 0.876 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.71 was 70% above NVTS's recorded price of $6.87 (8 analysts)
- **[medium] `options_pc_ratio_extreme`:** NVTS put/call volume ratio fell to the 1st percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** NVTS shows unusual volume drop: 4.33M vs 8.92M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
