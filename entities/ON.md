---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -64.46
quant_composite_score: 17.77
market_cap: 24824671864.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 32.63
s5_dtc: 2.87
s5_pc_vol: 0.78
s5_em_5d_pct: 9.21
s5_div: null
s5_wc_mat: 0.582
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5c9240b5354de26c1df617fd90ad9f53ee4c8ba462bb4b3c1e526600cf874db7
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.46 / 17.77 |
| Market Cap | $24.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 63.77 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.282 / 0.933 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6872 / 0.7938 / 0.866 |
| Primary 0.45d Spread / OI / DTE | 38.99% / 936 / 31 |
| 25d Skew Norm / 5d Delta | 0.0278 / -0.0498 |
| 25d Call Wing (Spread / OI) | 19.55% / 1573.0 |
| 25d Put Wing (Spread / OI) | 52.17% / 4061.0 |
| Risk Note |  | convexity_gate: spread 39.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.78%), QTUM (0.79%), SMH (0.56%)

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 32.63% | 2.87 | 0.7799 | 9.21% | None | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]], [[MCHP]], [[MPWR]], [[STM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.68 was 53% above ON's recorded price of $61.00 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ON sentiment reads bullish (1.00) while the share price fell 4.3% on Dec 14
- **[medium] `options_skew_extreme`:** ON 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
