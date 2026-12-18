---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -71.84
quant_composite_score: 14.08
market_cap: 61534705033.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.0
s5_sv_pct: 42.1
s5_dtc: 2.58
s5_pc_vol: 0.144
s5_em_5d_pct: 4.26
s5_div: 0.033
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 35106e95e6be205abc5e80b5ba194faf82fe800fb643ae67e60254e2a1cb1c6c
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.84 / 14.08 |
| Market Cap | $61.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.214 / 0.983 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3034 / 0.4334 / 0.700 |
| Primary 0.45d Spread / OI / DTE | 29.03% / 0 / 42 |
| 25d Skew Norm / 5d Delta | 0.1071 / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 1709.0 |
| 25d Put Wing (Spread / OI) | 56.52% / 0.0 |
| Risk Note |  | convexity_gate: spread 29.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.0 | 42.1% | 2.58 | 0.1437 | 4.26% | 0.0329 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** DLR put/call volume ratio fell to the 4th percentile of its 1-year range (0.14): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.45 was 29% above DLR's recorded price of $172.14 (33 analysts)
- **[medium] `price_sentiment_divergence`:** DLR price up 2.6% with lower than average volume (2.05M vs 2.64M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
