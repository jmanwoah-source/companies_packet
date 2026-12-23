---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 60.13
quant_composite_score: 80.06
market_cap: 18078344845.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 60.48
s5_dtc: 4.81
s5_pc_vol: 0.364
s5_em_5d_pct: 3.23
s5_div: 0.185
s5_wc_mat: 0.469
s5_updated: "2026-12-23"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3dcff4d232bebf05be0fca2a6b66cf6302216e18877e60b0390cd888f909a938
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.13 / 80.06 |
| Market Cap | $18.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 324.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.946 / 0.355 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2381 / 0.2887 / 0.825 |
| Primary 0.45d Spread / OI / DTE | 36.97% / 1 / 58 |
| 25d Skew Norm / 5d Delta | 0.0655 / -0.0578 |
| 25d Call Wing (Spread / OI) | 101.89% / 1.0 |
| 25d Put Wing (Spread / OI) | 68.91% / 0.0 |
| Risk Note |  | convexity_gate: spread 37.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: -8, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 60.48% | 4.81 | 0.3636 | 3.23% | 0.185 | 0.469 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.29) while the share price fell 2.1% on Dec 17
- **[medium] `price_sentiment_divergence`:** NDSN price down 2.1% with significantly lower volume (0 vs 439.91K average, 0.0x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** NDSN experiencing significant mention volume spike: 50 mentions (3.3σ above its recent baseline)

### SEC Item 1A Risk Diff (10-K 2026-12-16, mat=0.469)
- [MODIFIED] In an enterprise as diverse as ours, a wide range of factors could affect future performance. We discuss in this section the material risk factors that could materially and adversely affect our busine
- [MODIFIED] In 2026, approximately 31 percent of our revenue was generated in the United States, while approximately 69 percent was generated outside the United States. Conflicts in Europe and the Middle East hav

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
