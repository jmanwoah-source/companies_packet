---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 41.8
quant_composite_score: 70.9
market_cap: 52123874869.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.32
s5_sv_pct: 32.72
s5_dtc: 1.46
s5_pc_vol: 0.435
s5_em_5d_pct: 11.2
s5_div: -0.149
s5_wc_mat: 0.735
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7f9376bb725610ef31dc258db01317b553af0c10916eb12fb40c48240565e175
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.80 / 70.90 |
| Market Cap | $52.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 574.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.780 / 0.402 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8289 / 1.1620 / 0.713 |
| Primary 0.45d Spread / OI / DTE | 9.33% / 585 / 32 |
| 25d Skew Norm / 5d Delta | -0.0129 / -0.2149 |
| 25d Call Wing (Spread / OI) | 63.29% / 96.0 |
| 25d Put Wing (Spread / OI) | 59.79% / 131.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.32 | 32.72% | 1.46 | 0.4354 | 11.2% | -0.1486 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LITE put/call volume ratio fell to the 2nd percentile of its 1-year range (0.44): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** LITE 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $1026.03 was 78% above LITE's recorded price of $574.78 (26 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
