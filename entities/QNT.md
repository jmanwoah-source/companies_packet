---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -45.93
quant_composite_score: 27.03
market_cap: 13565634806.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.59
s5_sv_pct: 61.02
s5_dtc: 1.74
s5_pc_vol: 2.21
s5_em_5d_pct: 16.22
s5_div: -0.17
s5_wc_mat: 0.256
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: e77adc3ca34dfbb08ee9b9faa5500dc8eac337ff0b67f1c263468fc87c5223d6
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -45.93 / 27.03 |
| Market Cap | $13.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 51.52 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.392 / 0.814 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0360 / 1.4313 / 0.724 |
| Primary 0.45d Spread / OI / DTE | 16.87% / 788 / 38 |
| 25d Skew Norm / 5d Delta | -0.0052 / 0.0029 |
| 25d Call Wing (Spread / OI) | 81.82% / 395.0 |
| 25d Put Wing (Spread / OI) | 51.97% / 15.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.59 | 61.02% | 1.74 | 2.2102 | 16.22% | -0.1704 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 was 40% above QNT's recorded price of $50.47 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QNT surged to 107% of volume, well above its 20-day avg of 23%
- **[medium] `price_sentiment_divergence`:** QNT price down 2.0% with significantly lower volume (0 vs 4.31M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
