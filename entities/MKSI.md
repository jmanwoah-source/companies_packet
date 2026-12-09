---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 30.59
quant_composite_score: 65.3
market_cap: 14120507590.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 44.9
s5_dtc: 2.74
s5_pc_vol: 0.165
s5_em_5d_pct: 9.42
s5_div: 0.051
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 2bfa55793136d11e432b209535047346214ae1b1951e2a1c17f194d6c3d8d87c
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.59 / 65.30 |
| Market Cap | $14.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 208.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.711 / 0.442 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6626 / 0.8412 / 0.788 |
| Primary 0.45d Spread / OI / DTE | 21.43% / 227 / 37 |
| 25d Skew Norm / 5d Delta | 0.0961 / N/A |
| 25d Call Wing (Spread / OI) | 37.17% / 179.0 |
| 25d Put Wing (Spread / OI) | 34.32% / 21.0 |
| Risk Note |  | convexity_gate: spread 21.4% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 44.9% | 2.74 | 0.1654 | 9.42% | 0.0505 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.71 was 70% above MKSI's recorded price of $198.66 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MKSI surged to 155% of volume, well above its 20-day avg of 17%
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.50) while the share price fell 1.4% on Dec 7
<!-- STAGE5_END -->
