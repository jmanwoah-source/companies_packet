---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 47.73
quant_composite_score: 73.86
market_cap: 62680505708.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.08
s5_sv_pct: 52.82
s5_dtc: 1.46
s5_pc_vol: 0.198
s5_em_5d_pct: 8.73
s5_div: 0.185
s5_wc_mat: 0.735
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3a7404cc6fadacaad9d9388d352c7bd0ebfd0300c80d32b978a34ca7d9dfe34f
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.73 / 73.86 |
| Market Cap | $62.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 691.19 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.747 / 0.305 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6814 / 0.7968 / 0.855 |
| Primary 0.45d Spread / OI / DTE | 10.29% / 146 / 57 |
| 25d Skew Norm / 5d Delta | 0.0609 / -0.0100 |
| 25d Call Wing (Spread / OI) | 16.02% / 316.0 |
| 25d Put Wing (Spread / OI) | 11.73% / 180.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.08 | 52.82% | 1.46 | 0.1984 | 8.73% | 0.1852 | 0.735 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1027.07 was 59% above LITE's recorded price of $643.99 (25 analysts)
- **[high] `options_pc_ratio_extreme`:** LITE put/call volume ratio fell to the 0th percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** LITE shows unusual volume drop: 1.76M vs 3.68M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
