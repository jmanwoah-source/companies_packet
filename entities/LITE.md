---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 59.74
quant_composite_score: 79.87
market_cap: 52404091253.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.29
s5_sv_pct: 33.75
s5_dtc: 1.0
s5_pc_vol: 0.459
s5_em_5d_pct: 11.68
s5_div: 0.116
s5_wc_mat: 0.735
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a6626774d2336cfd10df5a7ab84a896eaa12daf1f4c05da4ea10b773f687e448
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 59.74 / 79.87 |
| Market Cap | $52.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 577.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.931 / 0.346 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8185 / 1.2695 / 0.645 |
| Primary 0.45d Spread / OI / DTE | 34.66% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.0980 / 0.0138 |
| 25d Call Wing (Spread / OI) | 69.18% / 0.0 |
| 25d Put Wing (Spread / OI) | 53.31% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.7%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / CALL |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 5340 chars / No |
| Primary Risk | The primary structural risk is the $1.55B convertible debt overhang and $2.35B purchase obligations, but the 31.58% YoY share count growth is classified as accretive funding (psfv_carveout=true) rather than a death spiral, leaving the thesis contested but not dead. |
| Tribunal Summary | Lumentum faces a significant capital structure risk with $1.55B in convertible notes and $2.35B in purchase obligations, creating a heavy fixed-cost burden if revenue growth stalls. However, the 31.58% YoY share count increase is not a dilution spiral; it is flagged as accretive funding for hyper-growth (PSFV 0.82), suggesting the equity issuance is supporting a capex ramp rather than masking insolvency. With an Altman Z-score of 5.43 and a 99-quarter runway, the balance sheet is fortress-grade, negating the typical 'dilution + debt' kill vector. The absence of specific customer concentration  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.29 | 33.75% | 1.0 | 0.4593 | 11.68% | 0.1158 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AAOI]], [[MRVL]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LITE put/call volume ratio fell to the 3rd percentile of its 1-year range (0.46): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $1026.03 was 77% above LITE's recorded price of $577.87 (26 analysts)
- **[medium] `options_pc_ratio_extreme`:** LITE put/call volume ratio fell to the 3rd percentile of its 1-year range (0.46): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
