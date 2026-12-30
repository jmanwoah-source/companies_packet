---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 44.13
quant_composite_score: 72.06
market_cap: 12840451998.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 36.55
s5_dtc: 4.6
s5_pc_vol: 0.219
s5_em_5d_pct: 8.32
s5_div: 0.654
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 25442a240cbb5983ddbe768517eed90185bb93f4942d9140448a66020b547933
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.13 / 72.06 |
| Market Cap | $12.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 189.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.671 / 0.269 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6524 / 0.6425 / 1.015 |
| Primary 0.45d Spread / OI / DTE | 24.06% / 281 / 51 |
| 25d Skew Norm / 5d Delta | 0.0426 / 0.0052 |
| 25d Call Wing (Spread / OI) | 81.19% / 28.0 |
| 25d Put Wing (Spread / OI) | 47.13% / 19.0 |
| Risk Note |  | convexity_gate: spread 24.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 36.55% | 4.6 | 0.2186 | 8.32% | 0.6542 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 74% above MKSI's recorded price of $188.70 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.75) while the share price fell 1.1% on Dec 29
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 24
<!-- STAGE5_END -->
