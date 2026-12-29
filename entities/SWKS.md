---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -17.23
quant_composite_score: 41.38
market_cap: 18421996393.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 46.91
s5_dtc: 7.95
s5_pc_vol: 3.626
s5_em_5d_pct: 6.74
s5_div: null
s5_wc_mat: 0.714
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5a0da52cc0ec03ab33501cdb199a786a76595c114eee951d1d2086f01c878ca5
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.23 / 41.38 |
| Market Cap | $18.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.466 / 0.614 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5459 / 0.5167 / 1.056 |
| Primary 0.45d Spread / OI / DTE | 20.41% / 19 / 52 |
| 25d Skew Norm / 5d Delta | 0.0454 / 0.0081 |
| 25d Call Wing (Spread / OI) | 56.41% / 58.0 |
| 25d Put Wing (Spread / OI) | 33.96% / 86.0 |
| Risk Note |  | convexity_gate: spread 20.4%; OI 19 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.91% | 7.95 | 3.6261 | 6.74% | None | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRUS]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in SWKS rose 35% to 28.63M shares (19.1% of float, ~8.0 days to cover)
- **[high] `volume_drop_anomaly`:** SWKS shows unusual volume drop: 635.41K vs 2.75M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (0.50) while the share price fell 0.9% on Dec 23

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
