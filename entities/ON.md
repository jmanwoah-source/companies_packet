---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.46
quant_composite_score: 44.27
market_cap: 25786204551.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.18
s5_sv_pct: 50.23
s5_dtc: 2.36
s5_pc_vol: 0.879
s5_em_5d_pct: 8.11
s5_div: 0.367
s5_wc_mat: 0.582
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 5396738027b4bb1a91e2ecbefcdeb01c3d98deb710967bc8b246653a8f021b0f
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.46 / 44.27 |
| Market Cap | $25.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 66.24 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.401 / 0.499 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.89%), QTUM (0.86%), SMH (0.56%)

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.18 | 50.23% | 2.36 | 0.8792 | 8.11% | 0.3666 | 0.582 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.36 sits 31% above current price $72.42 for ON (25 analysts)
- **[medium] `price_sentiment_divergence`:** ON price up 6.0% with lower than average volume (7.63M vs 9.62M average, 0.8x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** ON 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
