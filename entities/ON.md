---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -66.3
quant_composite_score: 16.85
market_cap: 27950626310.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 26.52
s5_dtc: 2.87
s5_pc_vol: 0.136
s5_em_5d_pct: 7.36
s5_div: 1.053
s5_wc_mat: 0.582
s5_updated: "2026-12-24"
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
wiki_state_hash: fcd9614f0187229636f161992c49f5e981534f9fac1884b926edb729669f6190
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.30 / 16.85 |
| Market Cap | $27.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 71.80 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.278 / 0.956 |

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

- Earnings: 2027-02-08 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.78%), QTUM (0.86%), SMH (0.57%)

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 26.52% | 2.87 | 0.1357 | 7.36% | 1.0532 | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[MCHP]], [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.48 was 34% above ON's recorded price of $69.32 (25 analysts)
- **[medium] `options_pc_ratio_extreme`:** ON put/call volume ratio fell to the 3rd percentile of its 1-year range (0.14): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** ON 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
