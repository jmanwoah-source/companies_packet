---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -81.94
quant_composite_score: 9.03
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
s5_d30: -9.54
s5_sv_pct: 50.51
s5_dtc: 2.02
s5_pc_vol: 0.468
s5_em_5d_pct: 13.68
s5_div: 0.016
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 0f9bf242d579a6c73dfabd8768364daa8ea9565b3b3d46178052bf60f4db598f
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.94 / 9.03 |
| Market Cap | $2.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.147 / 1.129 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9342 / 1.3028 / 0.717 |
| Primary 0.45d Spread / OI / DTE | 38.30% / 1567 / 38 |
| 25d Skew Norm / 5d Delta | 0.0459 / -0.0056 |
| 25d Call Wing (Spread / OI) | 79.07% / 337.0 |
| 25d Put Wing (Spread / OI) | 33.85% / 512.0 |
| Risk Note |  | convexity_gate: spread 38.3% |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 50.51% | 2.02 | 0.4681 | 13.68% | 0.0161 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 71% above OUST's recorded price of $29.64 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on OUST surged to 137% of volume, well above its 20-day avg of 23%
- **[medium] `price_sentiment_divergence`:** OUST price down 5.9% with lower than average volume (1.61M vs 2.53M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
