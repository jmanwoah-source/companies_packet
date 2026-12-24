---
ticker: ADI
name: "Analog Devices, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 0.46
quant_composite_score: 50.23
market_cap: 177214645033.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 31.28
s5_sv_pct: 34.36
s5_dtc: 1.61
s5_pc_vol: 0.608
s5_em_5d_pct: 5.29
s5_div: 0.046
s5_wc_mat: 0.712
s5_updated: "2026-12-24"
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
wiki_state_hash: 9b8ce5a52025a64f4ea034023ca6441d00016f24076d78c2e4373a058e848fbf
---

# Analog Devices, Inc. (ADI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.46 / 50.23 |
| Market Cap | $177.21B (Sweet Spot $2B-$80B: No) |
| Price | 367.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.523 / 0.519 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4126 / 0.6049 / 0.682 |
| Primary 0.45d Spread / OI / DTE | 13.40% / 5 / 57 |
| 25d Skew Norm / 5d Delta | 0.0933 / -0.0156 |
| 25d Call Wing (Spread / OI) | 34.67% / 35.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 152.0 |
| Risk Note |  | convexity_gate: OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.82%), XSD (2.77%), QTUM (1.24%), GRID (0.83%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[MCHP]], [[NXPI]], [[ON]], [[STM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.28 | 34.36% | 1.61 | 0.6084 | 5.29% | 0.0463 | 0.712 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** ADI shows unusual volume drop: 2.15M vs 4.46M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** ADI price down 3.2% with lower than average volume (3.53M vs 4.73M average, 0.7x), weak move that may not be sustainable
- **[medium] `trending_stock_bearish`:** ADI is trending bearish with a -4.7% price move and negative sentiment shift

### SEC Item 1A Risk Diff (10-K 2026-11-24, mat=0.712)
- [MODIFIED] We have significant operations and manufacturing facilities outside the United States, including in Ireland, the Philippines and Thailand. A significant portion of our revenue is, and is expected to c
- [MODIFIED] •political, legal and economic changes, crises or instability and civil unrest that may impact markets in which we do business, such as macroeconomic weakness related to trade and political disputes b
<!-- STAGE5_END -->
