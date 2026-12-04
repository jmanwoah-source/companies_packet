---
ticker: ON
name: "ON Semiconductor Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 32.56
quant_composite_score: 66.28
market_cap: 25786204551.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 45.23
s5_dtc: 2.36
s5_pc_vol: 0.874
s5_em_5d_pct: 8.87
s5_div: 0.323
s5_wc_mat: 0.582
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0ee1e97b95e051666b3eda923e2d0e3059e2f149a045f21524ab24eb231586a7
---

# ON Semiconductor Corporation (ON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.56 / 66.28 |
| Market Cap | $25.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 66.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.793 / 0.506 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6179 / 0.9074 / 0.681 |
| Primary 0.45d Spread / OI / DTE | 44.32% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.0759 / -0.0854 |
| 25d Call Wing (Spread / OI) | 63.44% / 0.0 |
| 25d Put Wing (Spread / OI) | 47.19% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.3%; OI 2 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALGM]], [[MCHP]], [[MPWR]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 45.23% | 2.36 | 0.8744 | 8.87% | 0.3226 | 0.582 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $94.76 was 32% above ON's $71.55 price on Dec 4 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ON sentiment reads bearish (-0.60) while the share price rose 2.6% on Dec 3
- **[medium] `mention_anomaly`:** ON experiencing significant mention volume spike: 10 mentions (2.2σ above its recent baseline)

### SEC Item 1A Risk Diff (10-Q 2026-11-02, mat=0.582)
- [MODIFIED] On October 1, 2026, we entered into the Amended Merger Agreement with Synaptics, pursuant to which Synaptics will become a wholly owned subsidiary of onsemi. Completion of the Merger is subject to cus
- [ADDED] As previously announced, the Amended Merger Agreement was entered into following Synaptics’ receipt of an unsolicited Acquisition Proposal from Cirrus Logic, Inc. Synaptics could in the future receive
<!-- STAGE5_END -->
