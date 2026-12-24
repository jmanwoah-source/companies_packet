---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 45.68
quant_composite_score: 72.84
market_cap: 14421418703.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.82
s5_sv_pct: 27.52
s5_dtc: 3.05
s5_pc_vol: 0.03
s5_em_5d_pct: 7.84
s5_div: 0.005
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: 00d2922055a2f261e8d36cba03bc1826d2bc65c40836e381349c43cbde55cb79
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.68 / 72.84 |
| Market Cap | $14.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 213.27 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.691 / 0.272 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6173 / 0.6817 / 0.905 |
| Primary 0.45d Spread / OI / DTE | 16.95% / 281 / 57 |
| 25d Skew Norm / 5d Delta | 0.0374 / -0.0610 |
| 25d Call Wing (Spread / OI) | 46.15% / 28.0 |
| 25d Put Wing (Spread / OI) | 45.16% / 19.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.82 | 27.52% | 3.05 | 0.0302 | 7.84% | 0.005 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 69% above MKSI's recorded price of $194.63 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.14) while the share price fell 5.8% on Dec 22
- **[medium] `price_sentiment_divergence`:** MKSI price down 5.8% with significantly lower volume (0 vs 1.14M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
