---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -17.3
quant_composite_score: 41.35
market_cap: 25786204551.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.3
s5_sv_pct: 47.15
s5_dtc: 2.36
s5_pc_vol: 2.759
s5_em_5d_pct: 8.04
s5_div: 0.438
s5_wc_mat: 0.582
s5_updated: "2026-12-03"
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
wiki_state_hash: 519b24558869aa90cc7df0e06511909b442e710584a6064487e70cbed750d2d5
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.30 / 41.35 |
| Market Cap | $25.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 66.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.534 / 0.683 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5572 / 0.9044 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 60.87% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.3403 / 0.1790 |
| 25d Call Wing (Spread / OI) | 128.29% / 0.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 0.0 |
| Risk Note |  | convexity_gate: spread 60.9%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.3 | 47.15% | 2.36 | 2.7593 | 8.04% | 0.438 | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[DIOD]], [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $94.76 sat 35% above ON's price of $69.76 when this signal was computed (25 analysts)
- **[medium] `options_pc_ratio_extreme`:** ON put/call volume ratio reached the 96th percentile of its 1-year range (2.76): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ON price down 3.7% with lower than average volume (6.10M vs 9.39M average, 0.6x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
