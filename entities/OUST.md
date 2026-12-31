---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -62.73
quant_composite_score: 18.64
market_cap: 2110348156.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.13
s5_sv_pct: 40.12
s5_dtc: 3.61
s5_pc_vol: 0.255
s5_em_5d_pct: 11.68
s5_div: 0.317
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 92e4000d558a0300d82a46ac803e38399dd3e6216c45b47ffa95e3b79aeb2bdc
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.73 / 18.64 |
| Market Cap | $2.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.103 / 0.729 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8708 / 0.6989 / 1.246 |
| Primary 0.45d Spread / OI / DTE | 19.35% / 415 / 50 |
| 25d Skew Norm / 5d Delta | 0.0082 / N/A |
| 25d Call Wing (Spread / OI) | 38.30% / 548.0 |
| 25d Put Wing (Spread / OI) | 43.75% / 28.0 |
| Risk Note |  | convexity_gate: spread 19.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-03-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 12.13 indicates fortress balance sheet, providing liquidity cushion to survive losses and avoid immediate bankruptcy risk. |
| Tribunal Summary | Strong balance sheet (AltmanZ 12.13) mitigates distress risk. High cash reserves allow continued operation despite significant losses ($60M net loss, $973M deficit) and high R&D burn ($65M). No immediate solvency threat. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.13 | 40.12% | 3.61 | 0.255 | 11.68% | 0.3169 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 84% above OUST's recorded price of $27.56 (6 analysts)
- **[medium] `price_sentiment_divergence`:** OUST price down 2.1% with lower than average volume (1.45M vs 1.87M average, 0.8x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** OUST shows unusual volume drop: 891.36K vs 1.90M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
