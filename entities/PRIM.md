---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 76.91
quant_composite_score: 88.46
market_cap: 3374969104.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 45.62
s5_dtc: 3.67
s5_pc_vol: 0.328
s5_em_5d_pct: 8.94
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a15dc75e802fcf0c071c5a50e2d22ae3b8059d8d8f26f42278610ae103ed9dae
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 76.91 / 88.46 |
| Market Cap | $3.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.011 / 0.145 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6611 / 0.9700 / 0.682 |
| Primary 0.45d Spread / OI / DTE | 53.16% / 327 / 30 |
| 25d Skew Norm / 5d Delta | 0.2104 / -0.0180 |
| 25d Call Wing (Spread / OI) | 83.87% / 1532.0 |
| 25d Put Wing (Spread / OI) | 114.29% / 10.0 |
| Risk Note |  | convexity_gate: spread 53.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14413 chars / No |
| Primary Risk | Moderate risk: Regulatory delays deferring $450M rev to 2027; thin short wing in options structure increases gamma risk. |
| Tribunal Summary | Thesis relies on 2027 realization of deferred 2026 revenue. Regulatory headwinds in renewables create execution risk. Thin options liquidity exacerbates volatility risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 45.62% | 3.67 | 0.3279 | 8.94% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $96.33 was 48% above PRIM's recorded price of $64.80 (15 analysts)
- **[medium] `price_sentiment_divergence`:** PRIM price up 2.2% with significantly lower volume (0 vs 962.17K average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on PRIM surged to 24% of volume, well above its 20-day avg of 16%

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
