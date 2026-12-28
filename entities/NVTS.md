---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -51.07
quant_composite_score: 24.46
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
s5_d30: -4.01
s5_sv_pct: 23.73
s5_dtc: 6.08
s5_pc_vol: 0.365
s5_em_5d_pct: 10.79
s5_div: 0.719
s5_wc_mat: 0.876
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: be20f5e773cde167695f304805ad9c72c2a45007e7c0ac0254125d7d1f59e48a
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.07 / 24.46 |
| Market Cap | $1.91B (Sweet Spot $2B-$80B: No) |
| Price | 7.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.306 / 0.785 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8607 / 0.9466 / 0.909 |
| Primary 0.45d Spread / OI / DTE | 33.04% / 437 / 53 |
| 25d Skew Norm / 5d Delta | -0.0706 / -0.0306 |
| 25d Call Wing (Spread / OI) | 58.46% / 1283.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 418.0 |
| Risk Note |  | convexity_gate: spread 33.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.53%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 23.73% | 6.08 | 0.3651 | 10.79% | 0.7187 | 0.876 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** NVTS shows unusual volume drop: 4.33M vs 8.92M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** NVTS sentiment reads bullish (0.67) while the share price fell 0.8% on Dec 23
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.71 was 65% above NVTS's recorded price of $7.09 (8 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
