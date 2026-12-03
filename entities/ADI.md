---
ticker: ADI
name: "Analog Devices, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.1
quant_composite_score: 64.05
market_cap: 167006038898.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 15.7
s5_sv_pct: 26.22
s5_dtc: 1.76
s5_pc_vol: 0.103
s5_em_5d_pct: 6.12
s5_div: 0.197
s5_wc_mat: 0.712
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 54e4c2a2f0cfd7c4e252167d5b37b4f21040c846d691bd09d228e0d4fe7d0aee
---

# Analog Devices, Inc. (ADI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.10 / 64.05 |
| Market Cap | $167.01B (Sweet Spot $2B-$80B: No) |
| Price | 346.00 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.789 / 0.543 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4042 / 1.0746 / 0.376 |
| Primary 0.45d Spread / OI / DTE | 17.96% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.2024 / -0.0913 |
| 25d Call Wing (Spread / OI) | 37.24% / 0.0 |
| 25d Put Wing (Spread / OI) | 26.26% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (4.90%), XSD (3.00%), QTUM (1.28%), GRID (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[MCHP]], [[NXPI]], [[ON]], [[STM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.7 | 26.22% | 1.76 | 0.1032 | 6.12% | 0.1973 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Nov 24 print (before open), 5 of 30 covering firms moved in the five sessions that followed: 5 lowered their target (Bernstein's Stacy Rasgon to $410, Morgan Stanley's Joseph Moore to $403, 3 others). 25 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $441.34 sat 25% above ADI's price of $351.77 when this signal was computed (32 analysts)
- **[medium] `options_pc_ratio_extreme`:** ADI put/call volume ratio fell to the 2nd percentile of its 1-year range (0.10): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-24, mat=0.712)
- [MODIFIED] We have significant operations and manufacturing facilities outside the United States, including in Ireland, the Philippines and Thailand. A significant portion of our revenue is, and is expected to c
- [MODIFIED] •political, legal and economic changes, crises or instability and civil unrest that may impact markets in which we do business, such as macroeconomic weakness related to trade and political disputes b
<!-- STAGE5_END -->
