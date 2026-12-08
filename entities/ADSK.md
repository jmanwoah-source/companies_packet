---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 11.1
quant_composite_score: 55.55
market_cap: 50304800000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.44
s5_sv_pct: 59.42
s5_dtc: 4.35
s5_pc_vol: 0.765
s5_em_5d_pct: 5.5
s5_div: -0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4e2d79239950a2345958abf02a6eb9f2c44807ed036e4cce0d0a1b05abefc922
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 11.10 / 55.55 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 241.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.670 / 0.576 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3399 / 0.3907 / 0.870 |
| Primary 0.45d Spread / OI / DTE | 82.35% / 943 / 38 |
| 25d Skew Norm / 5d Delta | 0.0671 / 0.1183 |
| 25d Call Wing (Spread / OI) | 68.09% / 696.0 |
| 25d Put Wing (Spread / OI) | 68.35% / 571.0 |
| Risk Note |  | convexity_gate: spread 82.4% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.44 | 59.42% | 4.35 | 0.7649 | 5.5% | -0.1794 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 was 29% above ADSK's recorded price of $237.82 (34 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ADSK surged to 202% of volume, well above its 20-day avg of 23%
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.50) while the share price fell 1.7% on Dec 6
<!-- STAGE5_END -->
