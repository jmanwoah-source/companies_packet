---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 32.36
quant_composite_score: 66.18
market_cap: 3659208525.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.53
s5_sv_pct: 66.1
s5_dtc: 3.53
s5_pc_vol: 0.324
s5_em_5d_pct: 14.3
s5_div: 0.161
s5_wc_mat: 0.752
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 30f8e3f423f4df11a66ecd2f37c27a6fd3ac1d02f4d6e185f0926388751536fc
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.36 / 66.18 |
| Market Cap | $3.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.68 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.671 / 0.385 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.5967 / 1.4962 / 1.067 |
| Primary 0.45d Spread / OI / DTE | 142.32% / 8 / 49 |
| 25d Skew Norm / 5d Delta | 0.1354 / -0.0091 |
| 25d Call Wing (Spread / OI) | 195.83% / 0.0 |
| 25d Put Wing (Spread / OI) | 103.61% / 1.0 |
| Risk Note |  | convexity_gate: spread 142.3%; OI 8 < 100; IV 160% >= 150% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.24%), QTUM (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.53 | 66.1% | 3.53 | 0.324 | 14.3% | 0.1614 | 0.752 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[QBTS]], [[QUBT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 was 57% above RGTI's $12.03 price on Dec 4 (13 analysts)
- **[medium] `volume_spike_anomaly`:** RGTI shows unusual volume spike: 60.56M vs 21.44M average (2.8x normal), indicating increased interest or potential news catalyst
- **[medium] `options_pc_ratio_extreme`:** RGTI put/call volume ratio fell to the 4th percentile of its 1-year range (0.22): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
