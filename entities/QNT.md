---
ticker: QNT
name: "Quantinuum Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -23.84
quant_composite_score: 38.08
market_cap: 13328657490.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.79
s5_sv_pct: 46.62
s5_dtc: 1.82
s5_pc_vol: 1.229
s5_em_5d_pct: 14.57
s5_div: -0.042
s5_wc_mat: 0.256
s5_updated: "2026-12-15"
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
wiki_state_hash: bf45cb469ba738b8599e3df9cef173138f91a6a250530c4188049c97c450a0d1
---

# Quantinuum Inc. Class A Common Stock (QNT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.84 / 38.08 |
| Market Cap | $13.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.530 / 0.737 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0604 / 1.3547 / 0.783 |
| Primary 0.45d Spread / OI / DTE | 13.04% / 804 / 31 |
| 25d Skew Norm / 5d Delta | -0.0743 / -0.0437 |
| 25d Call Wing (Spread / OI) | 27.96% / 416.0 |
| 25d Put Wing (Spread / OI) | 42.86% / 286.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.79 | 46.62% | 1.82 | 1.2286 | 14.57% | -0.0423 | 0.256 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.31 was 42% above QNT's recorded price of $50.79 (13 analysts)
- **[medium] `volume_drop_anomaly`:** QNT shows unusual volume drop: 1.88M vs 4.24M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** QNT sentiment reads bullish (0.43) while the share price fell 5.9% on Dec 10
<!-- STAGE5_END -->
