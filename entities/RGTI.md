---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -67.26
quant_composite_score: 16.37
market_cap: 3659208525.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.63
s5_sv_pct: 70.85
s5_dtc: 3.91
s5_pc_vol: 0.612
s5_em_5d_pct: 13.68
s5_div: -0.155
s5_wc_mat: 0.752
s5_updated: "2026-12-11"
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
wiki_state_hash: f15edeb78b95fc547c4657c83a049ddf5172305920c092d1dbdfe601c29a54be
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.26 / 16.37 |
| Market Cap | $3.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.68 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.296 / 0.989 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0317 / 1.2507 / 0.825 |
| Primary 0.45d Spread / OI / DTE | 23.30% / 3233 / 35 |
| 25d Skew Norm / 5d Delta | 0.0304 / 0.0459 |
| 25d Call Wing (Spread / OI) | 20.69% / 2881.0 |
| 25d Put Wing (Spread / OI) | 15.62% / 2706.0 |
| Risk Note |  | convexity_gate: spread 23.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.24%), QTUM (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.63 | 70.85% | 3.91 | 0.6116 | 13.68% | -0.1547 | 0.752 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 was 78% above RGTI's recorded price of $10.66 (13 analysts)
- **[medium] `sentiment_price_divergence`:** RGTI sentiment reads bullish (0.33) while the share price fell 5.7% on Dec 10
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on RGTI surged to 36% of volume, well above its 20-day avg of 23%

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
