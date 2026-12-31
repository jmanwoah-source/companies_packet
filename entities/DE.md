---
ticker: DE
name: "Deere & Company"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -58.18
quant_composite_score: 20.91
market_cap: 172888167554.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -37.55
s5_sv_pct: 58.67
s5_dtc: 5.13
s5_pc_vol: 0.049
s5_em_5d_pct: 4.06
s5_div: -0.259
s5_wc_mat: 0.713
s5_updated: "2026-12-31"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 13a3f9c804d1a00393f300219bb0da9e253219fbf21add5d106da75570891413
---

# Deere & Company (DE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.18 / 20.91 |
| Market Cap | $172.89B (Sweet Spot $2B-$80B: No) |
| Price | 641.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.115 / 0.681 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3301 / 0.2687 / 1.228 |
| Primary 0.45d Spread / OI / DTE | 28.69% / 14 / 50 |
| 25d Skew Norm / 5d Delta | 0.1103 / N/A |
| 25d Call Wing (Spread / OI) | 47.92% / 163.0 |
| 25d Put Wing (Spread / OI) | 40.91% / 10.0 |
| Risk Note |  | convexity_gate: spread 28.7%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.22%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.55 | 58.67% | 5.13 | 0.0491 | 4.06% | -0.2585 | 0.713 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** DE put/call volume ratio fell to the 0th percentile of its 1-year range (0.05): call activity is unusually dominant relative to this stock's own history.
- **[high] `volume_drop_anomaly`:** DE shows unusual volume drop: 257.85K vs 948.55K average (0.3x normal), indicating decreased interest or consolidation phase
- **[high] `sec_filing_risk_change`:** DE heavily rewrote the Risk Factors section in its new 10-K (filed 2026-12-17) vs the prior 10-K; change score 0.71 on a 0 to 1 scale

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.713)
- [MODIFIED] Our financial results largely depend upon the agricultural market business cycle, as well as general economic conditions and outlook. Negative conditions in the agricultural industry and general econo
- [MODIFIED] ●The imposition of tariffs and retaliatory tariffs has impacted, and we expect will continue to impact, the sourcing of parts and components, the cost and profitability of manufacturing operations, an
<!-- STAGE5_END -->
