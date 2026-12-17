---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -86.41
quant_composite_score: 6.8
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
s5_d30: -14.72
s5_sv_pct: 49.69
s5_dtc: 2.82
s5_pc_vol: 0.237
s5_em_5d_pct: 12.92
s5_div: -0.074
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 1741ce003644537b321fcce324daa09c41ee5f95f4f854fece851cf056536c79
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.41 / 6.80 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.103 / 1.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8333 / 1.2407 / 0.672 |
| Primary 0.45d Spread / OI / DTE | 56.18% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1274 / 0.0896 |
| 25d Call Wing (Spread / OI) | 114.29% / 3.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 1.0 |
| Risk Note |  | convexity_gate: spread 56.2%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.72 | 49.69% | 2.82 | 0.2375 | 12.92% | -0.0739 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 92% above OUST's recorded price of $26.37 (6 analysts)
- **[medium] `sentiment_price_divergence`:** OUST sentiment reads bearish (-0.72) while the share price rose 3.4% on Dec 16
- **[medium] `price_sentiment_divergence`:** OUST price up 3.4% with significantly lower volume (0 vs 2.13M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
