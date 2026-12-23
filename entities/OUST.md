---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -70.15
quant_composite_score: 14.93
market_cap: 2200864645.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.33
s5_sv_pct: 57.99
s5_dtc: 2.82
s5_pc_vol: 0.415
s5_em_5d_pct: 10.93
s5_div: -0.01
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 544a5f242ed14a9d4d4f1fedf0e041f12bc0b9153d14ec1633c234fa165b95f1
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.15 / 14.93 |
| Market Cap | $2.20B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.187 / 0.926 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8849 / 0.9807 / 0.902 |
| Primary 0.45d Spread / OI / DTE | 27.59% / 170 / 58 |
| 25d Skew Norm / 5d Delta | 0.0049 / -0.0966 |
| 25d Call Wing (Spread / OI) | 46.15% / 90.0 |
| 25d Put Wing (Spread / OI) | 47.62% / 34.0 |
| Risk Note |  | convexity_gate: spread 27.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.12%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 12.13 indicates fortress balance sheet, providing liquidity cushion to survive losses and avoid immediate bankruptcy risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 12.13) mitigates distress risk. High cash reserves allow continued operation despite significant losses ($60M net loss, $973M deficit) and high R&D burn ($65M). No immediate solvency threat. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.33 | 57.99% | 2.82 | 0.4146 | 10.93% | -0.0097 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 71% above OUST's recorded price of $29.64 (6 analysts)
- **[medium] `mention_anomaly`:** OUST experiencing significant mention volume spike: 72 mentions (2.5σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** OUST price down 3.6% with significantly lower volume (0 vs 2.05M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
