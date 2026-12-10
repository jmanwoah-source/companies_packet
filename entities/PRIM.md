---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 71.51
quant_composite_score: 85.75
market_cap: 3535181645.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 66.28
s5_dtc: 3.67
s5_pc_vol: 0.3
s5_em_5d_pct: 9.83
s5_div: -0.163
s5_wc_mat: 0.28
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b12d466991f51a9d2fc369b6384956cc2002b2cfca96bbb1c68cf51bc9f729ce
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.51 / 85.75 |
| Market Cap | $3.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.844 / 0.081 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7524 / 0.9513 / 0.791 |
| Primary 0.45d Spread / OI / DTE | 74.42% / 10 / 36 |
| 25d Skew Norm / 5d Delta | 0.0742 / N/A |
| 25d Call Wing (Spread / OI) | 76.54% / 772.0 |
| 25d Put Wing (Spread / OI) | 121.65% / 3.0 |
| Risk Note |  | convexity_gate: spread 74.4%; OI 10 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 66.28% | 3.67 | 0.3 | 9.83% | -0.1633 | 0.28 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.53 was 43% above PRIM's recorded price of $67.85 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PRIM surged to 159% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** PRIM price up 3.9% with lower than average volume (607.27K vs 1.14M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
