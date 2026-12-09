---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -86.44
quant_composite_score: 6.78
market_cap: 2298680852.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.48
s5_sv_pct: 59.81
s5_dtc: 2.02
s5_pc_vol: 0.404
s5_em_5d_pct: 13.75
s5_div: -0.004
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: c08276485ba4e95a4888b1157bd6668da50d60c3824cab6d19fc34ee0c851bcb
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.44 / 6.78 |
| Market Cap | $2.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.089 / 1.203 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8869 / 1.2358 / 0.718 |
| Primary 0.45d Spread / OI / DTE | 50.51% / 1566 / 37 |
| 25d Skew Norm / 5d Delta | 0.1627 / 0.0972 |
| 25d Call Wing (Spread / OI) | 100.00% / 156.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 511.0 |
| Risk Note |  | convexity_gate: spread 50.5% |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.48 | 59.81% | 2.02 | 0.4035 | 13.75% | -0.0043 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 75% above OUST's recorded price of $28.94 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on OUST surged to 123% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** OUST price down 2.4% with significantly lower volume (1.14M vs 2.47M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
