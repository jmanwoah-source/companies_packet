---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -78.63
quant_composite_score: 10.69
market_cap: 2110348156.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.17
s5_sv_pct: 40.56
s5_dtc: 3.61
s5_pc_vol: 0.559
s5_em_5d_pct: 11.27
s5_div: 0.521
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 72f92ac349949aa19f7810a09295bad7904a2d6542f96204450835f0667b28fc
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.63 / 10.69 |
| Market Cap | $2.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.100 / 1.002 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8426 / 0.8180 / 1.030 |
| Primary 0.45d Spread / OI / DTE | 50.98% / 398 / 51 |
| 25d Skew Norm / 5d Delta | 0.0725 / 0.0773 |
| 25d Call Wing (Spread / OI) | 19.05% / 566.0 |
| 25d Put Wing (Spread / OI) | 16.87% / 1288.0 |
| Risk Note |  | convexity_gate: spread 51.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.17 | 40.56% | 3.61 | 0.5589 | 11.27% | 0.5211 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 80% above OUST's recorded price of $28.15 (6 analysts)
- **[medium] `volume_drop_anomaly`:** OUST shows unusual volume drop: 891.36K vs 1.90M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** OUST price down 2.9% with lower than average volume (1.53M vs 2.01M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
