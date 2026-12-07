---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 51.66
quant_composite_score: 75.83
market_cap: 3659208525.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.91
s5_sv_pct: 66.67
s5_dtc: 3.53
s5_pc_vol: 1.036
s5_em_5d_pct: 14.23
s5_div: -0.146
s5_wc_mat: 0.752
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3d3b8838bae95e47574cf7e94ce9452abca2ebc90475e29266d6fb76318b066f
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 51.66 / 75.83 |
| Market Cap | $3.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.68 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.929 / 0.443 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0441 / 1.5265 / 0.684 |
| Primary 0.45d Spread / OI / DTE | 30.96% / 39 / 46 |
| 25d Skew Norm / 5d Delta | -0.0155 / -0.1532 |
| 25d Call Wing (Spread / OI) | 95.89% / 29.0 |
| 25d Put Wing (Spread / OI) | 100.95% / 1.0 |
| Risk Note |  | convexity_gate: spread 31.0%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.24%), QTUM (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.91 | 66.67% | 3.53 | 1.0356 | 14.23% | -0.1462 | 0.752 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** RGTI sentiment reads bearish (-0.20) while the share price rose 6.5% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 was 77% above RGTI's recorded price of $10.68 (13 analysts)
- **[medium] `volume_spike_anomaly`:** RGTI shows unusual volume spike: 60.56M vs 21.44M average (2.8x normal), indicating increased interest or potential news catalyst

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
