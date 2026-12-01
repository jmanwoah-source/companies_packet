---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: GOLDEN
net_score: 80.14
quant_composite_score: 90.07
market_cap: 3047715290.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 27.47
s5_dtc: 2.61
s5_pc_vol: 1.333
s5_em_5d_pct: 11.34
s5_div: 0.389
s5_wc_mat: 0.28
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: ace79f3ed4c1093e3a137dfbb77f3c866c82f5d115b3b3778ecb44befed668ee
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 80.14 / 90.07 |
| Market Cap | $3.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 58.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.012 / 0.075 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6650 / 1.1926 / 0.558 |
| Primary 0.45d Spread / OI / DTE | 22.73% / 477 / 46 |
| 25d Skew Norm / 5d Delta | 0.1198 / N/A |
| 25d Call Wing (Spread / OI) | 174.68% / 0.0 |
| 25d Put Wing (Spread / OI) | 62.50% / 11.0 |
| Risk Note |  | convexity_gate: spread 22.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14413 chars / No |
| Primary Risk | Moderate risk: Regulatory delays deferring $450M rev to 2027; thin short wing in options structure increases gamma risk. |
| Tribunal Summary | Thesis relies on 2027 realization of deferred 2026 revenue. Regulatory headwinds in renewables create execution risk. Thin options liquidity exacerbates volatility risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 27.47% | 2.61 | 1.3333 | 11.34% | 0.3889 | 0.28 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.67 sits 68% above current price $58.02 for PRIM (15 analysts)
- **[medium] `price_sentiment_divergence`:** PRIM price up 4.0% with significantly lower volume (497.09K vs 1.23M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** PRIM shows unusual volume drop: 497.09K vs 1.23M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
