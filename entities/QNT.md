---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -40.18
quant_composite_score: 29.91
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
s5_d30: -19.29
s5_sv_pct: 58.65
s5_dtc: 1.74
s5_pc_vol: 0.687
s5_em_5d_pct: 14.85
s5_div: -0.162
s5_wc_mat: 0.256
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: f6555bdc03c0deb36811aee0cb824ad8e1482cd50e522aac37d0a0a59c68365d
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -40.18 / 29.91 |
| Market Cap | $13.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 51.52 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.425 / 0.787 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0321 / 1.4207 / 0.727 |
| Primary 0.45d Spread / OI / DTE | 16.82% / 808 / 37 |
| 25d Skew Norm / 5d Delta | -0.0063 / N/A |
| 25d Call Wing (Spread / OI) | 48.10% / 375.0 |
| 25d Put Wing (Spread / OI) | 68.70% / 284.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.29 | 58.65% | 1.74 | 0.6867 | 14.85% | -0.1617 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 was 36% above QNT's recorded price of $51.96 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QNT surged to 110% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** QNT price up 3.0% with significantly lower volume (0 vs 4.33M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
