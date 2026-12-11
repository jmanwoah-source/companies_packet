---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 70.88
quant_composite_score: 85.44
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
s5_d30: -2.63
s5_sv_pct: 38.94
s5_dtc: 3.67
s5_pc_vol: 0.002
s5_em_5d_pct: 10.1
s5_div: -0.039
s5_wc_mat: 0.28
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 272e58c975cf786dcc69713a7ccc054c3d6cb211b2e6f73c0957acf39024b7e5
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.88 / 85.44 |
| Market Cap | $3.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.904 / 0.152 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6874 / 0.9726 / 0.707 |
| Primary 0.45d Spread / OI / DTE | 97.01% / 10 / 35 |
| 25d Skew Norm / 5d Delta | 0.2284 / N/A |
| 25d Call Wing (Spread / OI) | 103.16% / 1522.0 |
| 25d Put Wing (Spread / OI) | 143.86% / 3.0 |
| Risk Note |  | convexity_gate: spread 97.0%; OI 10 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.63 | 38.94% | 3.67 | 0.0023 | 10.1% | -0.0389 | 0.28 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $96.13 was 52% above PRIM's recorded price of $63.23 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** PRIM put/call volume ratio fell to the 0th percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PRIM price down 6.8% with significantly lower volume (0 vs 1.11M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
