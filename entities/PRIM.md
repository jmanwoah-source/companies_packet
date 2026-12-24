---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 64.99
quant_composite_score: 82.5
market_cap: 3812007904.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 10.53
s5_sv_pct: 54.73
s5_dtc: 3.67
s5_pc_vol: 0.121
s5_em_5d_pct: 9.21
s5_div: -0.467
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/skew_extreme
wiki_state_hash: 91cb8440d8200e36494a67c066a28d005744c6dee335d2750bfd70c4fe0a440c
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.99 / 82.50 |
| Market Cap | $3.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 72.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.876 / 0.217 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5882 / 0.6641 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 41.51% / 6 / 57 |
| 25d Skew Norm / 5d Delta | 0.3106 / 0.3826 |
| 25d Call Wing (Spread / OI) | 145.95% / 1.0 |
| 25d Put Wing (Spread / OI) | 74.45% / 1.0 |
| Risk Note |  | convexity_gate: spread 41.5%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 60, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]]
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.53 | 54.73% | 3.67 | 0.1212 | 9.21% | -0.4667 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.00 was 26% above PRIM's recorded price of $75.11 (15 analysts)
- **[medium] `price_sentiment_divergence`:** PRIM price up 2.9% with lower than average volume (542.30K vs 930.62K average, 0.6x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** PRIM put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
