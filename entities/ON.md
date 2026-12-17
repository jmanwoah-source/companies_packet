---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.72
quant_composite_score: 9.64
market_cap: 24824671864.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 39.82
s5_dtc: 2.87
s5_pc_vol: 1.85
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: 0.582
s5_updated: "2026-12-17"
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
wiki_state_hash: 72624c8736b69da810946d885062e7ca337c3d1afe963f4f57e932b2da2a3d60
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.72 / 9.64 |
| Market Cap | $24.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 63.77 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.176 / 1.127 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5461 / 0.8170 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 59.80% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.2375 / 0.0563 |
| 25d Call Wing (Spread / OI) | 70.65% / 148.0 |
| 25d Put Wing (Spread / OI) | 56.41% / 20.0 |
| Risk Note |  | convexity_gate: spread 59.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 39.82% | 2.87 | 1.85 | 9.01% | None | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $93.68 was 44% above ON's recorded price of $64.65 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ON price up 6.7% with significantly lower volume (0 vs 8.72M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ON sentiment reads bullish (0.67) while the share price fell 4.3% on Dec 14

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
