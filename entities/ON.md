---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -66.63
quant_composite_score: 16.69
market_cap: 25844597225.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.83
s5_sv_pct: 23.42
s5_dtc: 2.36
s5_pc_vol: 1.271
s5_em_5d_pct: 8.87
s5_div: 0.329
s5_wc_mat: 0.582
s5_updated: "2026-12-09"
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
wiki_state_hash: 37228120439e032a9e243cb9b8df7e0e601cb0faa178fe619f95c6b1e3d14d30
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.63 / 16.69 |
| Market Cap | $25.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 66.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.282 / 0.966 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5607 / 0.7831 / 0.716 |
| Primary 0.45d Spread / OI / DTE | 26.97% / 784 / 37 |
| 25d Skew Norm / 5d Delta | 0.2286 / 0.1527 |
| 25d Call Wing (Spread / OI) | 34.81% / 4429.0 |
| 25d Put Wing (Spread / OI) | 52.27% / 3856.0 |
| Risk Note |  | convexity_gate: spread 27.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.85%), QTUM (0.85%), SMH (0.57%)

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.83 | 23.42% | 2.36 | 1.2712 | 8.87% | 0.329 | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $94.48 was 51% above ON's recorded price of $62.22 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ON surged to 57% of volume, well above its 20-day avg of 13%
- **[medium] `price_sentiment_divergence`:** ON price down 2.7% with lower than average volume (6.72M vs 10.14M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
