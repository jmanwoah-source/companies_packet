---
ticker: DE
name: "Deere & Company"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -70.54
quant_composite_score: 14.73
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
s5_d30: 9.54
s5_sv_pct: 49.87
s5_dtc: 3.42
s5_pc_vol: 1.028
s5_em_5d_pct: 4.4
s5_div: -0.033
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ac060b3bd71f898a971b0c32b90a3e8fb6e95a1a271ac6d45951d337f511e8f6
---

# Deere & Company (DE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.54 / 14.73 |
| Market Cap | $169.65B (Sweet Spot $2B-$80B: No) |
| Price | 629.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.272 / 1.018 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3267 / 0.3839 / 0.851 |
| Primary 0.45d Spread / OI / DTE | 35.54% / 465 / 32 |
| 25d Skew Norm / 5d Delta | 0.0435 / -0.0974 |
| 25d Call Wing (Spread / OI) | 63.41% / 112.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 272.0 |
| Risk Note |  | convexity_gate: spread 35.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -19, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 49.87% | 3.42 | 1.0282 | 4.4% | -0.0332 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** DE sentiment reads bullish (0.25) while the share price fell 4.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** DE price down 4.4% with lower than average volume (960.68K vs 1.42M average, 0.7x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on DE surged to 216% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
