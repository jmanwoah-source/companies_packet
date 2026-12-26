---
ticker: OUST
name: "Ouster, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -73.0
quant_composite_score: 13.5
market_cap: 2110348156.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.47
s5_sv_pct: 49.5
s5_dtc: 3.61
s5_pc_vol: 0.225
s5_em_5d_pct: 10.86
s5_div: 0.176
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: acbb234086e0e525ea04b3214c9c29da6891b03545fc003c31129b46b93d699f
---

# Ouster, Inc. (OUST)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.00 / 13.50 |
| Market Cap | $2.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.171 / 0.960 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8462 / 0.8951 / 0.945 |
| Primary 0.45d Spread / OI / DTE | 20.18% / 169 / 57 |
| 25d Skew Norm / 5d Delta | -0.0048 / -0.1063 |
| 25d Call Wing (Spread / OI) | 19.61% / 108.0 |
| 25d Put Wing (Spread / OI) | 21.62% / 1277.0 |
| Risk Note |  | convexity_gate: spread 20.2% |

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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.47 | 49.5% | 3.61 | 0.2248 | 10.86% | 0.1759 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.83 was 75% above OUST's recorded price of $28.91 (6 analysts)
- **[medium] `volume_drop_anomaly`:** OUST shows unusual volume drop: 891.36K vs 1.90M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** OUST price down 2.9% with lower than average volume (1.53M vs 2.01M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
