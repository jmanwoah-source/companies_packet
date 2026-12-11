---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -77.56
quant_composite_score: 11.22
market_cap: 2298680852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 36.76
s5_sv_pct: 50.06
s5_dtc: 2.82
s5_pc_vol: 0.671
s5_em_5d_pct: 13.33
s5_div: -0.079
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 35e574c2af964bf582f05f82b47e873ab91037cbf0a80805c19361c61d0b4389
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.56 / 11.22 |
| Market Cap | $2.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.212 / 1.091 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9419 / 1.2602 / 0.747 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 1565 / 35 |
| 25d Skew Norm / 5d Delta | 0.0378 / -0.0394 |
| 25d Call Wing (Spread / OI) | 40.00% / 1971.0 |
| 25d Put Wing (Spread / OI) | 49.18% / 92.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 12.13 indicates fortress balance sheet, providing liquidity cushion to survive losses and avoid immediate bankruptcy risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 12.13) mitigates distress risk. High cash reserves allow continued operation despite significant losses ($60M net loss, $973M deficit) and high R&D burn ($65M). No immediate solvency threat. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 36.76 | 50.06% | 2.82 | 0.6707 | 13.33% | -0.0785 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 83% above OUST's recorded price of $27.68 (6 analysts)
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bullish (0.07) while the share price fell 6.8% on Dec 10
- **[medium] `price_sentiment_divergence`:** OUST price down 6.8% with lower than average volume (1.76M vs 2.38M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
