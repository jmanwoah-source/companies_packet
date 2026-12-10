---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -83.92
quant_composite_score: 8.04
market_cap: 2298680852.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 31.63
s5_sv_pct: 50.31
s5_dtc: 2.82
s5_pc_vol: 0.325
s5_em_5d_pct: 13.13
s5_div: 0.061
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 12dbd66eedfb3a57f330bc1819b6c39f7564f01c8a40d570aaeb1225d6d3bf18
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.92 / 8.04 |
| Market Cap | $2.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.49 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.106 / 1.142 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9443 / 1.2443 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 8.33% / 1574 / 36 |
| 25d Skew Norm / 5d Delta | 0.0705 / 0.0050 |
| 25d Call Wing (Spread / OI) | 18.18% / 1964.0 |
| 25d Put Wing (Spread / OI) | 48.48% / 96.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.63 | 50.31% | 2.82 | 0.3249 | 13.13% | 0.0614 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 71% above OUST's recorded price of $29.71 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on OUST surged to 67% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** OUST price up 2.7% with lower than average volume (1.54M vs 2.44M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
