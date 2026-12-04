---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: EMERGING_EDGE
net_score: 86.62
quant_composite_score: 93.31
market_cap: 18056074498.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.65
s5_sv_pct: 72.9
s5_dtc: 4.4
s5_pc_vol: 0.0
s5_em_5d_pct: 3.99
s5_div: -0.036
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 39ddc0097d241e59e70a3a84df730d37b2873002e28bf0c978f8a2ddb49c3878
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 86.62 / 93.31 |
| Market Cap | $18.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 324.17 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 1.174 / 0.054 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: 11, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No material bull traps detected. Strong fundamentals, high AltmanZ, positive earnings momentum, and no dilution or concentration risks. |
| Tribunal Summary | Low risk. Strong balance sheet, positive earnings momentum, no dilution, no customer concentration, no inventory stall. Thin short wing is the only structural risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.65 | 72.9% | 4.4 | 0.0 | 3.99% | -0.0364 | 0.0 |

### PRO Anomalies
- **[medium] `mention_anomaly`:** NDSN experiencing significant mention volume spike: 10 mentions (2.1σ above its recent baseline)
- **[high] `options_iv_rank_spike`:** NDSN implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 36%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `options_skew_extreme`:** NDSN 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
