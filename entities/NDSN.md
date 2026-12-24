---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 55.89
quant_composite_score: 77.94
market_cap: 18078344845.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.71
s5_sv_pct: 67.2
s5_dtc: 4.81
s5_pc_vol: 1.167
s5_em_5d_pct: 2.96
s5_div: -0.034
s5_wc_mat: 0.469
s5_updated: "2026-12-24"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 6ef6ffdc5d9572ed40a821e6d546a75cbf65494c21202d5e0a53ef5c062be492
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.89 / 77.94 |
| Market Cap | $18.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 324.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.905 / 0.368 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2416 / 0.2880 / 0.839 |
| Primary 0.45d Spread / OI / DTE | 33.77% / 1 / 57 |
| 25d Skew Norm / 5d Delta | 0.0393 / -0.0840 |
| 25d Call Wing (Spread / OI) | 95.95% / 1.0 |
| 25d Put Wing (Spread / OI) | 65.35% / 0.0 |
| Risk Note |  | convexity_gate: spread 33.8%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: -9, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.71 | 67.2% | 4.81 | 1.1667 | 2.96% | -0.0341 | 0.469 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (1.00) while the share price fell 0.5% on Dec 23
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.29) while the share price fell 2.1% on Dec 17
- **[medium] `price_sentiment_divergence`:** NDSN price down 2.1% with significantly lower volume (0 vs 439.91K average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-16, mat=0.469)
- [MODIFIED] In an enterprise as diverse as ours, a wide range of factors could affect future performance. We discuss in this section the material risk factors that could materially and adversely affect our busine
- [MODIFIED] In 2026, approximately 31 percent of our revenue was generated in the United States, while approximately 69 percent was generated outside the United States. Conflicts in Europe and the Middle East hav

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
