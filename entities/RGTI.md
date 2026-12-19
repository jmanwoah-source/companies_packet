---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -61.36
quant_composite_score: 19.32
market_cap: 4528163430.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.29
s5_sv_pct: 60.92
s5_dtc: 3.91
s5_pc_vol: 0.363
s5_em_5d_pct: 12.99
s5_div: 0.111
s5_wc_mat: 0.752
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c0cded7f2d1b8c95c8008b97e1f6a15936478a2441af173ad7d1c1c574553132
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.36 / 19.32 |
| Market Cap | $4.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.289 / 0.896 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8969 / 1.1972 / 0.749 |
| Primary 0.45d Spread / OI / DTE | 59.03% / 16 / 42 |
| 25d Skew Norm / 5d Delta | 0.2589 / N/A |
| 25d Call Wing (Spread / OI) | 194.74% / 7.0 |
| 25d Put Wing (Spread / OI) | 61.44% / 5.0 |
| Risk Note |  | convexity_gate: spread 59.0%; OI 16 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.06%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.29 | 60.92% | 3.91 | 0.3627 | 12.99% | 0.1112 | 0.752 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 was 68% above RGTI's recorded price of $11.25 (13 analysts)
- **[medium] `sentiment_price_divergence`:** RGTI sentiment reads bearish (-0.60) while the share price rose 8.0% on Dec 17
- **[medium] `price_sentiment_divergence`:** RGTI price up 8.0% with lower than average volume (19.31M vs 24.30M average, 0.8x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
