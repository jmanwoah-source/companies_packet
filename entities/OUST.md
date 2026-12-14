---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -77.56
quant_composite_score: 11.22
market_cap: 2032241185.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.61
s5_sv_pct: 43.57
s5_dtc: 2.82
s5_pc_vol: 0.416
s5_em_5d_pct: 12.99
s5_div: -0.181
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: fbaf276a5a5c5e1b7f361c0c9a654b5b5676ab6b91a7c80e08ce7f277884e490
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.56 / 11.22 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.212 / 1.091 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9558 / 1.2578 / 0.760 |
| Primary 0.45d Spread / OI / DTE | 53.66% / 332 / 32 |
| 25d Skew Norm / 5d Delta | -0.0162 / -0.1789 |
| 25d Call Wing (Spread / OI) | 50.00% / 236.0 |
| 25d Put Wing (Spread / OI) | 41.86% / 462.0 |
| Risk Note |  | convexity_gate: spread 53.7% |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.61 | 43.57% | 2.82 | 0.4162 | 12.99% | -0.1812 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 82% above OUST's recorded price of $27.84 (6 analysts)
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bullish (0.07) while the share price fell 6.8% on Dec 10
- **[medium] `price_sentiment_divergence`:** OUST price down 6.8% with lower than average volume (1.76M vs 2.38M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
