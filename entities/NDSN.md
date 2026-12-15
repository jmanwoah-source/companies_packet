---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 59.37
quant_composite_score: 79.69
market_cap: 18157447406.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 73.09
s5_dtc: 4.81
s5_pc_vol: 5.647
s5_em_5d_pct: 4.4
s5_div: -0.021
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 22000b157c8f3a6775c012dd42e5714d72a10749a38d431b247b804e166beea4
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.37 / 79.69 |
| Market Cap | $18.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 325.99 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.872 / 0.291 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3019 / 0.3383 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 24.22% / 56 / 31 |
| 25d Skew Norm / 5d Delta | 0.0278 / -0.0238 |
| 25d Call Wing (Spread / OI) | 69.71% / 1.0 |
| 25d Put Wing (Spread / OI) | 86.42% / 3.0 |
| Risk Note |  | convexity_gate: spread 24.2%; OI 56 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: 0, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: ROBO (1.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No material bull traps detected. Strong fundamentals, high AltmanZ, positive earnings momentum, and no dilution or concentration risks. |
| Tribunal Summary | Low risk. Strong balance sheet, positive earnings momentum, no dilution, no customer concentration, no inventory stall. Thin short wing is the only structural risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 73.09% | 4.81 | 5.6471 | 4.4% | -0.0212 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NDSN surged to 29% of volume, well above its 20-day avg of 19%
- **[medium] `options_pc_ratio_extreme`:** NDSN put/call volume ratio reached the 96th percentile of its 1-year range (5.65): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** NDSN price down 4.3% with significantly lower volume (0 vs 332.41K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
