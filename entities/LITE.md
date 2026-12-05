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
s5_d30: 11.14
s5_sv_pct: 35.4
s5_dtc: 1.0
s5_pc_vol: 0.513
s5_em_5d_pct: 10.72
s5_div: 0.148
s5_wc_mat: 0.735
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a81b427f35c25064cb5e570d131c66f4b820fdb156a5f20576792137776e4cbd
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
| IV 45d / RV 20d / Vol Ratio | 0.8010 / 1.4560 / 0.550 |
| Primary 0.45d Spread / OI / DTE | 34.71% / 0 / 49 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 55.43% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 59, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.14 | 35.4% | 1.0 | 0.5131 | 10.72% | 0.1478 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1026.03 was 67% above LITE's $612.64 price on Dec 4 (26 analysts)
- **[medium] `analyst_called_it`:** LITE rose 20.6% over the 5 sessions to Dec 2. Blayne Curtis at Jefferies raised its price target to $1250 on Oct 20, 35 days before the move began. Of the 11 firms that published a price target on LITE in the 90 days before the move, 4 had revised upward, 3 had revised downward and 4 left targets unchanged.
- **[medium] `options_pc_ratio_extreme`:** LITE put/call volume ratio fell to the 2nd percentile of its 1-year range (0.42): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
