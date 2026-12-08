---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 77.44
quant_composite_score: 88.72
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
s5_d30: 0.0
s5_sv_pct: 41.7
s5_dtc: 2.61
s5_pc_vol: 10.0
s5_em_5d_pct: 9.76
s5_div: -0.327
s5_wc_mat: 0.28
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a42c58d256e29aa02e9511391a63716ceccb14d88745b8175ea1db32366f4448
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.44 / 88.72 |
| Market Cap | $3.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.957 / 0.080 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6443 / 0.9922 / 0.649 |
| Primary 0.45d Spread / OI / DTE | 68.49% / 500 / 38 |
| 25d Skew Norm / 5d Delta | -0.0750 / -0.2273 |
| 25d Call Wing (Spread / OI) | 135.80% / 502.0 |
| 25d Put Wing (Spread / OI) | 113.40% / 2.0 |
| Risk Note |  | convexity_gate: spread 68.5% |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 41.7% | 2.61 | 10.0 | 9.76% | -0.3267 | 0.28 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $97.53 was 52% above PRIM's recorded price of $64.15 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PRIM surged to 261% of volume, well above its 20-day avg of 13%
- **[medium] `options_pc_ratio_extreme`:** PRIM put/call volume ratio reached the 99th percentile of its 1-year range (10.00): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
