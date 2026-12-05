---
ticker: ADI
name: "Analog Devices, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 67.27
quant_composite_score: 83.63
market_cap: 168980185427.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.7
s5_sv_pct: 27.53
s5_dtc: 1.76
s5_pc_vol: 0.57
s5_em_5d_pct: 6.12
s5_div: -0.021
s5_wc_mat: 0.712
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d64ee2e69e59897813f70b6e2f127f4a02164c4033a4dbaacc8b97b6a416cbdb
---

# Analog Devices, Inc. (ADI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 67.27 / 83.63 |
| Market Cap | $168.98B (Sweet Spot $2B-$80B: No) |
| Price | 350.09 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.094 / 0.401 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4510 / 1.0806 / 0.417 |
| Primary 0.45d Spread / OI / DTE | 17.87% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.1308 / -0.1629 |
| 25d Call Wing (Spread / OI) | 42.04% / 0.0 |
| 25d Put Wing (Spread / OI) | 36.73% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -11, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: SMH (4.85%), XSD (2.84%), QTUM (1.22%), GRID (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MCHP]], [[NXPI]], [[ON]], [[STM]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.7 | 27.53% | 1.76 | 0.5698 | 6.12% | -0.0215 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TXN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $441.34 was 25% above ADI's $351.77 price on Dec 3 (32 analysts)
- **[medium] `price_sentiment_divergence`:** ADI price up 4.0% with lower than average volume (3.98M vs 6.35M average, 0.6x), weak move that may not be sustainable
- **[medium] `analyst_reaction`:** After the Nov 24 print (before open), 5 of 30 covering firms moved in the five sessions that followed: 5 lowered their target (Bernstein's Stacy Rasgon to $410, Morgan Stanley's Joseph Moore to $403, 3 others). 25 firms have not published since.

### SEC Item 1A Risk Diff (10-K 2026-11-24, mat=0.712)
- [MODIFIED] We have significant operations and manufacturing facilities outside the United States, including in Ireland, the Philippines and Thailand. A significant portion of our revenue is, and is expected to c
- [MODIFIED] •political, legal and economic changes, crises or instability and civil unrest that may impact markets in which we do business, such as macroeconomic weakness related to trade and political disputes b
<!-- STAGE5_END -->
