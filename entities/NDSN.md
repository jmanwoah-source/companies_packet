---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 45.47
quant_composite_score: 72.74
market_cap: 18096791007.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.52
s5_sv_pct: 65.22
s5_dtc: 3.17
s5_pc_vol: 0.0
s5_em_5d_pct: 2.96
s5_div: null
s5_wc_mat: 0.469
s5_updated: "2026-12-30"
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
wiki_state_hash: 80de3e507be44cb212018f85949a7fe7d760b6ba167965651381cd57121d5628
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.47 / 72.74 |
| Market Cap | $18.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 326.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.842 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2489 / 0.2899 / 0.859 |
| Primary 0.45d Spread / OI / DTE | 43.39% / 1 / 51 |
| 25d Skew Norm / 5d Delta | 0.0755 / 0.0362 |
| 25d Call Wing (Spread / OI) | 140.98% / 1.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 0.0 |
| Risk Note |  | convexity_gate: spread 43.4%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: -15, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.35%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No material bull traps detected. Strong fundamentals, high AltmanZ, positive earnings momentum, and no dilution or concentration risks. |
| Tribunal Summary | Low risk. Strong balance sheet, positive earnings momentum, no dilution, no customer concentration, no inventory stall. Thin short wing is the only structural risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.52 | 65.22% | 3.17 | 0.0 | 2.96% | None | 0.469 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.50) while the share price fell 0.9% on Dec 28
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (1.00) while the share price fell 0.9% on Dec 28
- **[medium] `sentiment_price_divergence`:** NDSN sentiment reads bullish (0.90) while the share price fell 0.5% on Dec 23

### SEC Item 1A Risk Diff (10-K 2026-12-16, mat=0.469)
- [MODIFIED] In an enterprise as diverse as ours, a wide range of factors could affect future performance. We discuss in this section the material risk factors that could materially and adversely affect our busine
- [MODIFIED] In 2026, approximately 31 percent of our revenue was generated in the United States, while approximately 69 percent was generated outside the United States. Conflicts in Europe and the Middle East hav

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
