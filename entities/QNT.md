---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -75.83
quant_composite_score: 12.09
market_cap: 17825960333.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 52.88
s5_dtc: 1.82
s5_pc_vol: 1.107
s5_em_5d_pct: 14.23
s5_div: 0.055
s5_wc_mat: 0.256
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: e56463ea1b9956e19aa6fafb9672e54bb33ace1772da944c4e8ae473607da3bf
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.83 / 12.09 |
| Market Cap | $17.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.70 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.223 / 1.067 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9464 / 1.1874 / 0.797 |
| Primary 0.45d Spread / OI / DTE | 18.92% / 36 / 60 |
| 25d Skew Norm / 5d Delta | -0.0231 / 0.0913 |
| 25d Call Wing (Spread / OI) | 47.89% / 0.0 |
| 25d Put Wing (Spread / OI) | 39.13% / 363.0 |
| Risk Note |  | convexity_gate: OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 52.88% | 1.82 | 1.1066 | 14.23% | 0.0554 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[high] `mentions_3std_deviation`:** QNT Mentions is significantly above, 6.4 standard deviations above baseline (current: 57.00, baseline: 10.34)
- **[high] `mention_anomaly`:** QNT experiencing extreme mention volume spike: 57 mentions (4.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** QNT price up 7.8% with lower than average volume (2.83M vs 4.34M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
