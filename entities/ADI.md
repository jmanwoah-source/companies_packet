---
ticker: ADI
name: "Analog Devices, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 4.42
quant_composite_score: 52.21
market_cap: 173435288719.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 36.66
s5_sv_pct: 45.6
s5_dtc: 3.07
s5_pc_vol: 1.425
s5_em_5d_pct: 5.84
s5_div: 0.309
s5_wc_mat: 0.712
s5_updated: "2026-12-31"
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
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: d3fd0644dbec7b5a77282b2f7dc149717fb2bc407cef06b5e66a81a2285ed6e5
---

# Analog Devices, Inc. (ADI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 4.42 / 52.21 |
| Market Cap | $173.44B (Sweet Spot $2B-$80B: No) |
| Price | 359.32 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.572 / 0.534 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4584 / 0.5268 / 0.870 |
| Primary 0.45d Spread / OI / DTE | 13.93% / 22 / 50 |
| 25d Skew Norm / 5d Delta | 0.1003 / N/A |
| 25d Call Wing (Spread / OI) | 41.67% / 3125.0 |
| 25d Put Wing (Spread / OI) | 27.27% / 44.0 |
| Risk Note |  | convexity_gate: OI 22 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.55%), XSD (2.63%), QTUM (1.16%), GRID (0.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[MCHP]], [[NXPI]], [[ON]], [[STM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 36.66 | 45.6% | 3.07 | 1.4252 | 5.84% | 0.3089 | 0.712 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ADI sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 30
- **[medium] `volume_drop_anomaly`:** ADI shows unusual volume drop: 1.91M vs 3.89M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** ADI shows unusual volume drop: 1.96M vs 4.04M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-24, mat=0.712)
- [MODIFIED] We have significant operations and manufacturing facilities outside the United States, including in Ireland, the Philippines and Thailand. A significant portion of our revenue is, and is expected to c
- [MODIFIED] •political, legal and economic changes, crises or instability and civil unrest that may impact markets in which we do business, such as macroeconomic weakness related to trade and political disputes b
<!-- STAGE5_END -->
