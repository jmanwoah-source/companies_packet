---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -75.73
quant_composite_score: 12.14
market_cap: 2200864645.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.97
s5_sv_pct: 48.28
s5_dtc: 2.82
s5_pc_vol: 0.35
s5_em_5d_pct: 12.65
s5_div: -0.11
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 8a797df29b16abfcc025108f24bbd7a2d0de5365b09da7ec44b98f0086d85cbd
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.73 / 12.14 |
| Market Cap | $2.20B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 1.065 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8596 / 1.1126 / 0.773 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 169 / 59 |
| 25d Skew Norm / 5d Delta | 0.0234 / -0.1040 |
| 25d Call Wing (Spread / OI) | 32.00% / 372.0 |
| 25d Put Wing (Spread / OI) | 43.24% / 1273.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.97 | 48.28% | 2.82 | 0.3499 | 12.65% | -0.1104 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 75% above OUST's recorded price of $29.00 (6 analysts)
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bearish (-0.34) while the share price rose 10.0% on Dec 17
- **[medium] `price_sentiment_divergence`:** OUST price up 10.0% with significantly lower volume (0 vs 2.13M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
