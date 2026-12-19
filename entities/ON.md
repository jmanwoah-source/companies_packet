---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -74.72
quant_composite_score: 12.64
market_cap: 27950626310.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.82
s5_sv_pct: 43.77
s5_dtc: 2.87
s5_pc_vol: 0.353
s5_em_5d_pct: 8.18
s5_div: null
s5_wc_mat: 0.582
s5_updated: "2026-12-18"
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
wiki_state_hash: ad2f2a300972c4b0722b5db6ad83e6668bbfcb496a4d821f0903a64c63cd920c
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.72 / 12.64 |
| Market Cap | $27.95B (Sweet Spot $2B-$80B: Yes) |
| Price | 71.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.200 / 1.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5775 / 0.8803 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 40.91% / 7 / 42 |
| 25d Skew Norm / 5d Delta | 0.1988 / N/A |
| 25d Call Wing (Spread / OI) | 140.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 92.40% / 5.0 |
| Risk Note |  | convexity_gate: spread 40.9%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.82 | 43.77% | 2.87 | 0.3527 | 8.18% | None | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SLAB]], [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.68 was 32% above ON's recorded price of $70.80 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ON price up 9.5% with significantly lower volume (0 vs 8.93M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ON price up 6.7% with significantly lower volume (0 vs 8.72M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
