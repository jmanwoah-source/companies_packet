---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 30.52
quant_composite_score: 65.26
market_cap: 13451741092.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 33.84
s5_dtc: 3.05
s5_pc_vol: 0.104
s5_em_5d_pct: 9.55
s5_div: -0.172
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 9d4f914b94259bc96ad65b9114e8349e1da7de77ffd2ba5e18b8d3da04a055bb
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.52 / 65.26 |
| Market Cap | $13.45B (Sweet Spot $2B-$80B: Yes) |
| Price | 198.93 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.680 / 0.412 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6784 / 0.8306 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 26.72% / 227 / 35 |
| 25d Skew Norm / 5d Delta | 0.0734 / N/A |
| 25d Call Wing (Spread / OI) | 46.40% / 251.0 |
| 25d Put Wing (Spread / OI) | 34.78% / 74.0 |
| Risk Note |  | convexity_gate: spread 26.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 33.84% | 3.05 | 0.104 | 9.55% | -0.1722 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.71 was 76% above MKSI's recorded price of $191.76 (14 analysts)
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.67) while the share price fell 5.2% on Dec 10
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MKSI surged to 28% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
