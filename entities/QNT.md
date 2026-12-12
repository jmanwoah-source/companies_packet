---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -42.93
quant_composite_score: 28.54
market_cap: 13328657490.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.91
s5_sv_pct: 60.28
s5_dtc: 1.82
s5_pc_vol: 0.454
s5_em_5d_pct: 14.09
s5_div: -0.039
s5_wc_mat: 0.256
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: e68e9fe3c31d66efe131da4118983a669c57a36b471fa81c1efa5771117298bf
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -42.93 / 28.54 |
| Market Cap | $13.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.383 / 0.773 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0256 / 1.4155 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 1498 / 35 |
| 25d Skew Norm / 5d Delta | 0.0687 / N/A |
| 25d Call Wing (Spread / OI) | 145.95% / 831.0 |
| 25d Put Wing (Spread / OI) | 61.82% / 5.0 |
| Risk Note |  | convexity_gate: spread 31.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.91 | 60.28% | 1.82 | 0.4541 | 14.09% | -0.0386 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 was 37% above QNT's recorded price of $51.75 (13 analysts)
- **[medium] `sentiment_price_divergence`:** QNT sentiment reads bullish (0.43) while the share price fell 5.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** QNT price down 5.9% with lower than average volume (2.89M vs 4.32M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
