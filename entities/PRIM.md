---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 76.47
quant_composite_score: 88.24
market_cap: 3047715290.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 35.92
s5_dtc: 2.61
s5_pc_vol: 0.061
s5_em_5d_pct: 11.48
s5_div: 0.233
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e15b2f8377fbb7734841e2d971c70ebba8298acd319248976dcee3c3e0493c7e
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 76.47 / 88.24 |
| Market Cap | $3.05B (Sweet Spot $2B-$80B: Yes) |
| Price | 58.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.980 / 0.124 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6328 / 1.1905 / 0.531 |
| Primary 0.45d Spread / OI / DTE | 63.74% / 0 / 45 |
| 25d Skew Norm / 5d Delta | 0.1523 / N/A |
| 25d Call Wing (Spread / OI) | 91.76% / 0.0 |
| 25d Put Wing (Spread / OI) | 77.97% / 2.0 |
| Risk Note |  | convexity_gate: spread 63.7%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 35.92% | 2.61 | 0.0612 | 11.48% | 0.2334 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.67 sits 64% above current price $59.38 for PRIM (15 analysts)
- **[medium] `price_sentiment_divergence`:** PRIM price up 4.0% with significantly lower volume (497.09K vs 1.23M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** PRIM shows unusual volume drop: 497.09K vs 1.23M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
