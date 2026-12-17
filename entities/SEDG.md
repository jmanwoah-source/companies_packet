---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -79.77
quant_composite_score: 10.12
market_cap: 1180707608.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.68
s5_sv_pct: 50.71
s5_dtc: 3.15
s5_pc_vol: 0.252
s5_em_5d_pct: 10.72
s5_div: 0.011
s5_wc_mat: 0.722
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: 6511fdf5925bafc2675ad71096ddc20cbd645f57588795a0b3482cc16a544b01
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.77 / 10.12 |
| Market Cap | $1.18B (Sweet Spot $2B-$80B: No) |
| Price | 19.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.121 / 1.049 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7196 / 0.6927 / 1.039 |
| Primary 0.45d Spread / OI / DTE | 43.59% / 16 / 43 |
| 25d Skew Norm / 5d Delta | 0.0361 / 0.0358 |
| 25d Call Wing (Spread / OI) | 57.14% / 2.0 |
| 25d Put Wing (Spread / OI) | 61.73% / 0.0 |
| Risk Note |  | convexity_gate: spread 43.6%; OI 16 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-03 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14696 chars / No |
| Customer Concentration | 18.6% |
| Primary Risk | Extreme distress (Z=0.39), massive losses, inventory issues, and tariff headwinds confirm bearish thesis. No fortress balance sheet or rebound catalysts. |
| Tribunal Summary | Short squeeze risk exists (20.6% float, 3.5 days to cover) and sentiment divergence, but fundamental fragility (distress, losses, tariffs) overwhelmingly supports PUT thesis over 30-60 DTE. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.68 | 50.71% | 3.15 | 0.2523 | 10.72% | 0.0111 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.00 was 50% above SEDG's recorded price of $19.28 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price up 5.9% with lower than average volume (1.69M vs 2.36M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SEDG price down 2.1% with lower than average volume (1.35M vs 2.68M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
