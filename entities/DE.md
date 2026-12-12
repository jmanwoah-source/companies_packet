---
ticker: DE
name: "Deere & Company"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -72.87
quant_composite_score: 13.57
market_cap: 169653701739.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.73
s5_sv_pct: 59.89
s5_dtc: 3.42
s5_pc_vol: 1.353
s5_em_5d_pct: 4.61
s5_div: -0.197
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: cd4c025a146ea4ae892825a1a172eed1ccaf6a154990a3a778b18ff3c19c2274
---

# Deere & Company (DE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.87 / 13.57 |
| Market Cap | $169.65B (Sweet Spot $2B-$80B: No) |
| Price | 629.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.231 / 1.018 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3089 / 0.3872 / 0.798 |
| Primary 0.45d Spread / OI / DTE | 37.59% / 466 / 35 |
| 25d Skew Norm / 5d Delta | 0.0567 / -0.1054 |
| 25d Call Wing (Spread / OI) | 75.00% / 637.0 |
| 25d Put Wing (Spread / OI) | 49.71% / 272.0 |
| Risk Note |  | convexity_gate: spread 37.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -17, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.73 | 59.89% | 3.42 | 1.3532 | 4.61% | -0.1972 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** DE sentiment reads bullish (0.25) while the share price fell 4.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** DE price down 4.4% with lower than average volume (960.68K vs 1.42M average, 0.7x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DE surged to 216% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
