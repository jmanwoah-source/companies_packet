---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 22.97
quant_composite_score: 61.49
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
s5_d30: 4.01
s5_sv_pct: 37.17
s5_dtc: 2.74
s5_pc_vol: 0.494
s5_em_5d_pct: 9.62
s5_div: 0.06
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ecab73b9b39c91bbf023bc89fe9031066091ef101a3cebb3262723073644f8d5
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.97 / 61.49 |
| Market Cap | $14.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 208.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.657 / 0.458 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6572 / 0.9059 / 0.726 |
| Primary 0.45d Spread / OI / DTE | 25.60% / 227 / 38 |
| 25d Skew Norm / 5d Delta | 0.0954 / -0.0018 |
| 25d Call Wing (Spread / OI) | 89.36% / 179.0 |
| 25d Put Wing (Spread / OI) | 53.33% / 66.0 |
| Risk Note |  | convexity_gate: spread 25.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 37.17% | 2.74 | 0.4941 | 9.62% | 0.0603 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.71 was 67% above MKSI's recorded price of $201.57 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MKSI surged to 186% of volume, well above its 20-day avg of 17%
- **[medium] `sentiment_price_divergence`:** MKSI sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 7
<!-- STAGE5_END -->
