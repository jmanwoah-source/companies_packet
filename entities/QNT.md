---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -55.06
quant_composite_score: 22.47
market_cap: 13328657490.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 52.22
s5_dtc: 1.82
s5_pc_vol: 1.096
s5_em_5d_pct: 15.12
s5_div: 0.023
s5_wc_mat: 0.256
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/sympathy_lag
wiki_state_hash: a95b8d0ba5affd811a732f9c535b67f309a5ab8d30dc830074836512c6335d04
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.06 / 22.47 |
| Market Cap | $13.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.307 / 0.833 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9871 / 1.2831 / 0.769 |
| Primary 0.45d Spread / OI / DTE | 8.70% / 819 / 29 |
| 25d Skew Norm / 5d Delta | 0.0557 / -0.0130 |
| 25d Call Wing (Spread / OI) | 18.18% / 500.0 |
| 25d Put Wing (Spread / OI) | 26.67% / 1208.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 52.22% | 1.82 | 1.0956 | 15.12% | 0.0228 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.31 was 33% above QNT's recorded price of $54.01 (13 analysts)
- **[medium] `sentisense_score_3std_deviation`:** QNT SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 44.93, baseline: 7.03)
- **[medium] `mention_anomaly`:** QNT experiencing significant mention volume spike: 26 mentions (2.2σ above its recent baseline)
<!-- STAGE5_END -->
