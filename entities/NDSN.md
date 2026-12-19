---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 39.04
quant_composite_score: 69.52
market_cap: 18078344845.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.51
s5_sv_pct: 54.16
s5_dtc: 4.81
s5_pc_vol: 0.173
s5_em_5d_pct: 3.37
s5_div: -0.199
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ace3b3d7f77b9a1fb23005eae606a73fb702759c1df222170bbbbda41c82ce81
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.04 / 69.52 |
| Market Cap | $18.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 324.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.787 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2190 / 0.3536 / 0.619 |
| Primary 0.45d Spread / OI / DTE | 75.86% / 80 / 28 |
| 25d Skew Norm / 5d Delta | 0.1233 / 0.0573 |
| 25d Call Wing (Spread / OI) | 173.33% / 15.0 |
| 25d Put Wing (Spread / OI) | 147.83% / 13.0 |
| Risk Note |  | convexity_gate: spread 75.9%; OI 80 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: -4, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.61%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No material bull traps detected. Strong fundamentals, high AltmanZ, positive earnings momentum, and no dilution or concentration risks. |
| Tribunal Summary | Low risk. Strong balance sheet, positive earnings momentum, no dilution, no customer concentration, no inventory stall. Thin short wing is the only structural risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.51 | 54.16% | 4.81 | 0.1734 | 3.37% | -0.1987 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.29) while the share price fell 2.1% on Dec 17
- **[medium] `price_sentiment_divergence`:** NDSN price down 2.1% with significantly lower volume (0 vs 439.91K average, 0.0x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** NDSN experiencing significant mention volume spike: 50 mentions (3.3σ above its recent baseline)

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
