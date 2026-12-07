---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 83.41
quant_composite_score: 91.71
market_cap: 3858922358.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.04
s5_sv_pct: 43.92
s5_dtc: 3.05
s5_pc_vol: 0.47
s5_em_5d_pct: 12.51
s5_div: 0.267
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: f1ae936e04f077997ce2c79ad0b7b618508f6870e82ac30b72a9ba9bb2bf1f38
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 83.41 / 91.71 |
| Market Cap | $3.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.76 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.208 / 0.186 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9058 / 1.2316 / 0.736 |
| Primary 0.45d Spread / OI / DTE | 13.19% / 5 / 46 |
| 25d Skew Norm / 5d Delta | 0.0678 / 0.0791 |
| 25d Call Wing (Spread / OI) | 25.77% / 9.0 |
| 25d Put Wing (Spread / OI) | 17.46% / 0.0 |
| Risk Note |  | convexity_gate: OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (4.49%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Pre-revenue stage with no customer concentration or WIP stall. Risk stems from binary regulatory execution and high IV premium (0.877) rather than fundamental dilution or churn. |
| Tribunal Summary | Strong balance sheet (AltmanZ 20.76) and clear path to commercialization (Groves-1 op, fuel control). However, zero revenue history and extreme options skew (99th percentile) suggest high volatility risk for a 30-60 DTE call. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.04 | 43.92% | 3.05 | 0.4698 | 12.51% | 0.2665 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 was 180% above OKLO's recorded price of $19.76 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 2nd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** OKLO 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri

### Active Narratives
- Oklo Posts Q3 2026 Loss Narrower Than Expected, Revenue Above Estimates, Reserves Capacity for 27 Reactors *(sent=0.5384615384615384)*
- Oklo executives sell stock as shares trade far below their high *(sent=-0.375)*
<!-- STAGE5_END -->
