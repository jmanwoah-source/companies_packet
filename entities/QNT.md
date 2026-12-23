---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -72.64
quant_composite_score: 13.68
market_cap: 17825960333.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.97
s5_sv_pct: 39.67
s5_dtc: 1.82
s5_pc_vol: 2.591
s5_em_5d_pct: 13.61
s5_div: 0.183
s5_wc_mat: 0.256
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 94f10660b281fdbded5b56dc489a7c9538f26cedeedf8f1b6c4c37d61c3f8813
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.64 / 13.68 |
| Market Cap | $17.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.223 / 1.006 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9878 / 1.2389 / 0.797 |
| Primary 0.45d Spread / OI / DTE | 36.11% / 113 / 58 |
| 25d Skew Norm / 5d Delta | -0.0584 / 0.0053 |
| 25d Call Wing (Spread / OI) | 54.26% / 107.0 |
| 25d Put Wing (Spread / OI) | 42.76% / 2779.0 |
| Risk Note |  | convexity_gate: spread 36.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.97 | 39.67% | 1.82 | 2.591 | 13.61% | 0.1831 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** QNT sentiment reads bullish (0.43) while the share price fell 6.0% on Dec 22
- **[medium] `price_sentiment_divergence`:** QNT price down 6.0% with lower than average volume (3.45M vs 4.76M average, 0.7x), weak move that may not be sustainable
- **[high] `mentions_3std_deviation`:** QNT Mentions is significantly above, 6.5 standard deviations above baseline (current: 88.00, baseline: 14.10)
<!-- STAGE5_END -->
