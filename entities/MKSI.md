---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 40.68
quant_composite_score: 70.34
market_cap: 14421418703.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.85
s5_sv_pct: 32.8
s5_dtc: 3.05
s5_pc_vol: 0.522
s5_em_5d_pct: 7.91
s5_div: -0.045
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
wiki_state_hash: c85204661031222b30f84873d538462fa841fd79baec6d37473d16db4011b42f
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.68 / 70.34 |
| Market Cap | $14.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 213.27 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.778 / 0.410 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5912 / 0.7277 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 17.66% / 281 / 58 |
| 25d Skew Norm / 5d Delta | 0.1896 / 0.0912 |
| 25d Call Wing (Spread / OI) | 71.56% / 32.0 |
| 25d Put Wing (Spread / OI) | 42.70% / 8.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.85 | 32.8% | 3.05 | 0.5217 | 7.91% | -0.0447 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AEIS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 69% above MKSI's recorded price of $195.13 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.14) while the share price fell 5.8% on Dec 22
- **[medium] `price_sentiment_divergence`:** MKSI price down 5.8% with significantly lower volume (0 vs 1.14M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
