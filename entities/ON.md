---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -68.5
quant_composite_score: 15.75
market_cap: 26856736896.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.65
s5_sv_pct: 26.79
s5_dtc: 3.33
s5_pc_vol: 0.888
s5_em_5d_pct: 7.01
s5_div: 1.053
s5_wc_mat: 0.582
s5_updated: "2026-12-25"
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
- signal/sympathy_lag
wiki_state_hash: 875e04bbadcc6d5c33893f6d9b8d797f8e1e19b90112da803e32bb00ee69d88f
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.50 / 15.75 |
| Market Cap | $26.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 68.99 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.264 / 0.977 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5616 / 0.7144 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 18.87% / 806 / 57 |
| 25d Skew Norm / 5d Delta | 0.0926 / -0.1062 |
| 25d Call Wing (Spread / OI) | 11.52% / 556.0 |
| 25d Put Wing (Spread / OI) | 14.88% / 2286.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 44, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.65 | 26.79% | 3.33 | 0.8881 | 7.01% | 1.0532 | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.48 was 35% above ON's recorded price of $68.99 (25 analysts)
- **[medium] `volume_drop_anomaly`:** ON shows unusual volume drop: 3.51M vs 9.08M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** ON put/call volume ratio fell to the 3rd percentile of its 1-year range (0.14): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
