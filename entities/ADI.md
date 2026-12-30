---
ticker: ADI
name: "Analog Devices, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -4.73
quant_composite_score: 47.63
market_cap: 173435288719.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.86
s5_sv_pct: 40.24
s5_dtc: 3.07
s5_pc_vol: 1.026
s5_em_5d_pct: 5.84
s5_div: 0.324
s5_wc_mat: 0.712
s5_updated: "2026-12-30"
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
wiki_state_hash: 09c10ceb938505594fdf5cc8d23d97446f9295347ea066d16eea1b9502f65063
---

# Analog Devices, Inc. (ADI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.73 / 47.63 |
| Market Cap | $173.44B (Sweet Spot $2B-$80B: No) |
| Price | 359.32 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.514 / 0.554 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4545 / 0.5573 / 0.816 |
| Primary 0.45d Spread / OI / DTE | 14.88% / 19 / 51 |
| 25d Skew Norm / 5d Delta | 0.0805 / -0.0128 |
| 25d Call Wing (Spread / OI) | 45.78% / 3138.0 |
| 25d Put Wing (Spread / OI) | 31.25% / 40.0 |
| Risk Note |  | convexity_gate: OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.55%), XSD (2.63%), QTUM (1.16%), GRID (0.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[MCHP]], [[NXPI]], [[ON]], [[STM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.86 | 40.24% | 3.07 | 1.0261 | 5.84% | 0.3236 | 0.712 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** ADI shows unusual volume drop: 1.96M vs 4.04M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** ADI shows unusual volume drop: 1.84M vs 4.15M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** ADI shows unusual volume drop: 1.41M vs 4.29M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-24, mat=0.712)
- [MODIFIED] We have significant operations and manufacturing facilities outside the United States, including in Ireland, the Philippines and Thailand. A significant portion of our revenue is, and is expected to c
- [MODIFIED] •political, legal and economic changes, crises or instability and civil unrest that may impact markets in which we do business, such as macroeconomic weakness related to trade and political disputes b
<!-- STAGE5_END -->
