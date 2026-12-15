---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 50.25
quant_composite_score: 75.13
market_cap: 13451741092.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.68
s5_sv_pct: 32.36
s5_dtc: 3.05
s5_pc_vol: 0.699
s5_em_5d_pct: 9.83
s5_div: -0.06
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d47cb93fa755abe46605b355298de42d2bf1c51d79b16675090b30371cefb890
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 50.25 / 75.13 |
| Market Cap | $13.45B (Sweet Spot $2B-$80B: Yes) |
| Price | 198.93 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.863 / 0.393 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6964 / 0.8422 / 0.827 |
| Primary 0.45d Spread / OI / DTE | 17.74% / 42 / 31 |
| 25d Skew Norm / 5d Delta | 0.0291 / -0.0961 |
| 25d Call Wing (Spread / OI) | 35.29% / 136.0 |
| 25d Put Wing (Spread / OI) | 62.18% / 6.0 |
| Risk Note |  | convexity_gate: OI 42 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.68 | 32.36% | 3.05 | 0.6991 | 9.83% | -0.0602 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 69% above MKSI's recorded price of $195.06 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.50) while the share price fell 1.9% on Dec 14
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.67) while the share price fell 5.2% on Dec 10
<!-- STAGE5_END -->
