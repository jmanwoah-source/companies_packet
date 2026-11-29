---
ticker: OKLO
name: "Oklo Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 64.54
quant_composite_score: 82.27
market_cap: 4071788014.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.33
s5_sv_pct: 52.11
s5_dtc: 3.05
s5_pc_vol: 0.24
s5_em_5d_pct: 12.99
s5_div: 0.476
s5_wc_mat: 0.727
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 547611696cea88a006c07999a789d9d2ae7f3580da8134ecfc54a69fbf035f4b
---

# Oklo Inc. (OKLO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 64.54 / 82.27 |
| Market Cap | $4.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.85 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.803 / 0.151 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8723 / 1.2074 / 0.723 |
| Primary 0.45d Spread / OI / DTE | 12.75% / 1498 / 48 |
| 25d Skew Norm / 5d Delta | 0.1301 / N/A |
| 25d Call Wing (Spread / OI) | 33.68% / 2411.0 |
| 25d Put Wing (Spread / OI) | 18.60% / 1065.0 |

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.33 | 52.11% | 3.05 | 0.2404 | 12.99% | 0.4761 | 0.727 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** OKLO 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_pc_ratio_extreme`:** OKLO put/call volume ratio fell to the 3rd percentile of its 1-year range (0.24): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.43 sits 165% above current price $20.85 for OKLO (21 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-11-06, mat=0.727)
- [MODIFIED] There are numerous factors that affect our business and operating results, many of which are beyond our control. Except as provided below, there are no material changes to the risk factors previously 
- [MODIFIED] Investor expectations regarding the growth of AI and data centers, their associated electricity requirements, and the role of nuclear energy in meeting those requirements may influence the trading pri
<!-- STAGE5_END -->
