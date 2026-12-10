---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -55.08
quant_composite_score: 22.46
market_cap: 13565634806.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.03
s5_sv_pct: 57.54
s5_dtc: 1.82
s5_pc_vol: 1.187
s5_em_5d_pct: 14.43
s5_div: -0.08
s5_wc_mat: 0.256
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/sympathy_lag
wiki_state_hash: c8c9eb3712b914fa061cc628286cc4866b0e759db0513eb3154fc07447a9d8f1
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.08 / 22.46 |
| Market Cap | $13.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 51.52 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.336 / 0.863 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0033 / 1.4133 / 0.710 |
| Primary 0.45d Spread / OI / DTE | 9.52% / 1500 / 36 |
| 25d Skew Norm / 5d Delta | -0.0306 / N/A |
| 25d Call Wing (Spread / OI) | 35.62% / 410.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 19.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.03 | 57.54% | 1.82 | 1.187 | 14.43% | -0.0799 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 was 29% above QNT's recorded price of $54.97 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QNT surged to 104% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** QNT price up 5.8% with lower than average volume (3.34M vs 4.42M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
