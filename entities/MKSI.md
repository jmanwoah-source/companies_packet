---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 47.75
quant_composite_score: 73.88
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
s5_d30: 6.57
s5_sv_pct: 39.24
s5_dtc: 4.6
s5_pc_vol: 0.145
s5_em_5d_pct: 8.45
s5_div: 0.597
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 6c39d950cd3133397280abf513c660df27e931a403cdeaca9a464fcfde4fc05f
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.75 / 73.88 |
| Market Cap | $12.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 189.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.700 / 0.258 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6592 / 0.6006 / 1.098 |
| Primary 0.45d Spread / OI / DTE | 22.86% / 5 / 50 |
| 25d Skew Norm / 5d Delta | 0.0595 / N/A |
| 25d Call Wing (Spread / OI) | 53.44% / 10.0 |
| 25d Put Wing (Spread / OI) | 51.35% / 16.0 |
| Risk Note |  | convexity_gate: spread 22.9%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.57 | 39.24% | 4.6 | 0.1446 | 8.45% | 0.597 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 76% above MKSI's recorded price of $186.99 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.80) while the share price fell 1.1% on Dec 29
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.75) while the share price fell 1.1% on Dec 29
<!-- STAGE5_END -->
