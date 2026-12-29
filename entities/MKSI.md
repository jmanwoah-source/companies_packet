---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 35.45
quant_composite_score: 67.73
market_cap: 12840451998.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 31.82
s5_dtc: 4.6
s5_pc_vol: 0.899
s5_em_5d_pct: 8.04
s5_div: 0.716
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: e9309c0f7bc6d2b4694ddffbfc2e4c77d8ecd964cffb763587bdfcf0a7d22d0f
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.45 / 67.73 |
| Market Cap | $12.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 189.89 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.637 / 0.323 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6096 / 0.6640 / 0.918 |
| Primary 0.45d Spread / OI / DTE | 14.56% / 281 / 52 |
| 25d Skew Norm / 5d Delta | 0.0653 / 0.0279 |
| 25d Call Wing (Spread / OI) | 69.09% / 28.0 |
| 25d Put Wing (Spread / OI) | 45.16% / 19.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 31.82% | 4.6 | 0.8994 | 8.04% | 0.7164 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AEIS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 73% above MKSI's recorded price of $190.71 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 24
- **[medium] `price_sentiment_divergence`:** MKSI price down 2.4% with significantly lower volume (412.01K vs 1.07M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
