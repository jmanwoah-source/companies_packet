---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 64.59
quant_composite_score: 82.29
market_cap: 4071788014.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.92
s5_sv_pct: 52.26
s5_dtc: 3.05
s5_pc_vol: 0.618
s5_em_5d_pct: 11.68
s5_div: 0.289
s5_wc_mat: 0.727
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 06d8939a7d96dcff64e60c75d9d498c48ca94fdc3e51e0147beb575c71ff34eb
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 64.59 / 82.29 |
| Market Cap | $4.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.913 / 0.260 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0373 / 1.2503 / 0.830 |
| Primary 0.45d Spread / OI / DTE | 126.18% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1808 / 0.0507 |
| 25d Call Wing (Spread / OI) | 157.36% / 0.0 |
| 25d Put Wing (Spread / OI) | 198.71% / 0.0 |
| Risk Note |  | convexity_gate: spread 126.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (4.39%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | 10-K explicitly states no binding PPAs and reliance on non-binding LOIs which may be rescinded, creating high execution risk for CALL thesis. |
| Tribunal Summary | CALL setup faces severe thesis risk: 10-K confirms no binding revenue contracts, only non-binding LOIs (Meta, Eielson) that can be rescinded. HALEU supply chain is immature. Thin options liquidity (IV 0.87) amplifies downside if catalysts delay. Fundamental loss profile (Piotroski 3/9) further weakens conviction. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.92 | 52.26% | 3.05 | 0.6183 | 11.68% | 0.2895 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 sat 144% above OKLO's price of $22.68 when this signal was computed (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** OKLO 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri
<!-- STAGE5_END -->
