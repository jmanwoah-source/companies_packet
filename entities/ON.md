---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -69.26
quant_composite_score: 15.37
market_cap: 26856736896.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.65
s5_sv_pct: 26.79
s5_dtc: 3.33
s5_pc_vol: 0.888
s5_em_5d_pct: 7.01
s5_div: 0.989
s5_wc_mat: 0.582
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7fb737be329ed47560dc7d00ff76d8de7866e61715e5f1e12a94c8508e390d01
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.26 / 15.37 |
| Market Cap | $26.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 68.99 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.984 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5716 / 0.7144 / 0.800 |
| Primary 0.45d Spread / OI / DTE | 12.88% / 382 / 53 |
| 25d Skew Norm / 5d Delta | 0.1071 / 0.0327 |
| 25d Call Wing (Spread / OI) | 37.50% / 556.0 |
| 25d Put Wing (Spread / OI) | 29.71% / 2230.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.70%), QTUM (1.19%), SMH (0.69%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 5000% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=52 C=95 fin=50 mc=24645600999 kill=50% HIGH_RISK |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.65 | 26.79% | 3.33 | 0.8881 | 7.01% | 0.9894 | 0.582 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.48 was 35% above ON's recorded price of $68.99 (25 analysts)
- **[medium] `volume_drop_anomaly`:** ON shows unusual volume drop: 3.51M vs 9.08M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** ON put/call volume ratio fell to the 3rd percentile of its 1-year range (0.14): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
