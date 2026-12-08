---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 40.45
quant_composite_score: 70.23
market_cap: 18727809262.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -36.53
s5_sv_pct: 77.39
s5_dtc: 4.4
s5_pc_vol: 2.5
s5_em_5d_pct: 4.19
s5_div: -0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: cd5d4bd1157d2c900d5a868850ff33753f3dec9768a6ce79edec99734996aaac
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.45 / 70.23 |
| Market Cap | $18.73B (Sweet Spot $2B-$80B: Yes) |
| Price | 336.23 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.671 / 0.306 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2947 / 0.3231 / 0.912 |
| Primary 0.45d Spread / OI / DTE | 38.34% / 0 / 38 |
| 25d Skew Norm / 5d Delta | 0.1571 / -0.0779 |
| 25d Call Wing (Spread / OI) | 101.54% / 1.0 |
| 25d Put Wing (Spread / OI) | 76.60% / 0.0 |
| Risk Note |  | convexity_gate: spread 38.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: 7, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -36.53 | 77.39% | 4.4 | 2.5 | 4.19% | -0.028 | 0.0 |

### PRO Anomalies
- **[medium] `earnings_upcoming`:** Nordson Corporation (NDSN) reports earnings on 2026-12-15 (after close). Estimated EPS: $3.46 (Q4 2026)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NDSN surged to 307% of volume, well above its 20-day avg of 19%
- **[medium] `price_sentiment_divergence`:** NDSN price down 2.4% with significantly lower volume (0 vs 305.53K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
