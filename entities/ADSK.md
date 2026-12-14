---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -4.23
quant_composite_score: 47.88
market_cap: 47723520000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.07
s5_sv_pct: 75.71
s5_dtc: 4.24
s5_pc_vol: 0.592
s5_em_5d_pct: 5.29
s5_div: -0.237
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 81e2f350f0474b39199c9e17794073300ca7adb04600a0dc3be443719c8075ea
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.23 / 47.88 |
| Market Cap | $47.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 229.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.501 / 0.537 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4027 / 0.3996 / 1.008 |
| Primary 0.45d Spread / OI / DTE | 29.19% / 89 / 32 |
| 25d Skew Norm / 5d Delta | 0.0134 / 0.0333 |
| 25d Call Wing (Spread / OI) | 40.00% / 1024.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 288.0 |
| Risk Note |  | convexity_gate: spread 29.2%; OI 89 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.07 | 75.71% | 4.24 | 0.5918 | 5.29% | -0.2366 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $308.42 was 34% above ADSK's recorded price of $229.44 (34 analysts)
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.50) while the share price fell 2.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ADSK price down 2.7% with lower than average volume (1.37M vs 2.00M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
