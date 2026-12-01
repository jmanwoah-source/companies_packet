---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -44.05
quant_composite_score: 27.98
market_cap: 8957742549.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 68.02
s5_dtc: 1.74
s5_pc_vol: 1.608
s5_em_5d_pct: 14.16
s5_div: 0.632
s5_wc_mat: 0.256
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: 491c50241dd72e17ab560aa32c701cf3740e29f7c8362ec52ad5a0d5830af40f
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.05 / 27.98 |
| Market Cap | $8.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.02 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.403 / 0.805 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9119 / 1.3892 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 262 / 45 |
| 25d Skew Norm / 5d Delta | -0.0081 / N/A |
| 25d Call Wing (Spread / OI) | 36.36% / 414.0 |
| 25d Put Wing (Spread / OI) | 63.64% / 20.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 68.02% | 1.74 | 1.6084 | 14.16% | 0.6318 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.15 sits 92% above current price $36.95 for QNT (13 analysts)
- **[medium] `sentiment_anomaly`:** QNT showing significant sentiment anomaly: -1.00 (3.1σ below its recent baseline)
- **[high] `sentiment_3std_deviation`:** QNT Sentiment is significantly below, 4.0 standard deviations below baseline (current: -1.00, baseline: 0.32)
<!-- STAGE5_END -->
