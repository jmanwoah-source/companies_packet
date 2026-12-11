---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 43.59
quant_composite_score: 71.79
market_cap: 18727809262.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.44
s5_sv_pct: 71.69
s5_dtc: 4.81
s5_pc_vol: 0.1
s5_em_5d_pct: 4.33
s5_div: 0.054
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 431d5dee3083b79dfeff61eb1d90433e6cac5b7a1b36fc107991fc56a9397ed3
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.59 / 71.79 |
| Market Cap | $18.73B (Sweet Spot $2B-$80B: Yes) |
| Price | 336.23 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.650 / 0.253 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3025 / 0.3232 / 0.936 |
| Primary 0.45d Spread / OI / DTE | 33.64% / 2 / 35 |
| 25d Skew Norm / 5d Delta | 0.0965 / N/A |
| 25d Call Wing (Spread / OI) | 98.73% / 2.0 |
| 25d Put Wing (Spread / OI) | 67.80% / 0.0 |
| Risk Note |  | convexity_gate: spread 33.6%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: 4, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: ROBO (1.68%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No material bull traps detected. Strong fundamentals, high AltmanZ, positive earnings momentum, and no dilution or concentration risks. |
| Tribunal Summary | Low risk. Strong balance sheet, positive earnings momentum, no dilution, no customer concentration, no inventory stall. Thin short wing is the only structural risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 71.69% | 4.81 | 0.1 | 4.33% | 0.0538 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NDSN price down 4.3% with significantly lower volume (0 vs 332.41K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.40) while the share price fell 4.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NDSN surged to 229% of volume, well above its 20-day avg of 20%

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
