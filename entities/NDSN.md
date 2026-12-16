---
ticker: NDSN
name: "Nordson Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 60.13
quant_composite_score: 80.07
market_cap: 18157447406.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.86
s5_sv_pct: 65.23
s5_dtc: 4.81
s5_pc_vol: 1.322
s5_em_5d_pct: 4.19
s5_div: -0.134
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 52dd79dd9e1594abb25726cc6290700eb606ae9b39c6cd54f781eb0b547e0ec0
---

# Nordson Corporation (NDSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.13 / 80.07 |
| Market Cap | $18.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 325.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.974 / 0.383 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2354 / 0.3428 / 0.687 |
| Primary 0.45d Spread / OI / DTE | 41.13% / 10 / 30 |
| 25d Skew Norm / 5d Delta | 0.1661 / 0.0696 |
| 25d Call Wing (Spread / OI) | 103.88% / 16.0 |
| 25d Put Wing (Spread / OI) | 94.12% / 4.0 |
| Risk Note |  | convexity_gate: spread 41.1%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-15 (days: -1, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.86 | 65.23% | 4.81 | 1.3218 | 4.19% | -0.1336 | 0.0 |

### PRO Anomalies
- **[high] `mentions_3std_deviation`:** NDSN Mentions is significantly above, 14.1 standard deviations above baseline (current: 48.00, baseline: 4.15)
- **[high] `sentisense_score_3std_deviation`:** NDSN SentiSense Score is significantly above, 4.2 standard deviations above baseline (current: 42.81, baseline: 4.47)
- **[high] `mention_anomaly`:** NDSN experiencing extreme mention volume spike: 48 mentions (4.8σ above its recent baseline)

### Active Narratives
- Nordson Posts Strong Q3 2026 Results, Raises Guidance as AI Demand Boosts Backlog *(sent=0.6428571428571429)*
<!-- STAGE5_END -->
