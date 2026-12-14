---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 79.57
quant_composite_score: 89.79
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
s5_d30: -8.03
s5_sv_pct: 45.08
s5_dtc: 3.67
s5_pc_vol: 27.5
s5_em_5d_pct: 9.21
s5_div: -0.039
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 7d02fc8faef80c46ecd0f5e920b168511c7562a01c9dc1b6a7a4e4342d69d152
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 79.57 / 89.79 |
| Market Cap | $3.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.027 / 0.103 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6806 / 0.9762 / 0.697 |
| Primary 0.45d Spread / OI / DTE | 74.13% / 10 / 32 |
| 25d Skew Norm / 5d Delta | -0.0441 / -0.1092 |
| 25d Call Wing (Spread / OI) | 116.67% / 1522.0 |
| 25d Put Wing (Spread / OI) | 91.76% / 3.0 |
| Risk Note |  | convexity_gate: spread 74.1%; OI 10 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 45.08% | 3.67 | 27.5 | 9.21% | -0.0389 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** PRIM put/call volume ratio reached the 100th percentile of its 1-year range (27.50): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** PRIM 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $96.13 was 49% above PRIM's recorded price of $64.25 (15 analysts)

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
