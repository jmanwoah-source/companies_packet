---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 43.27
quant_composite_score: 71.64
market_cap: 46669177292.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.09
s5_sv_pct: 28.47
s5_dtc: 1.0
s5_pc_vol: 0.555
s5_em_5d_pct: 13.54
s5_div: 0.111
s5_wc_mat: 0.735
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0bf8d7449b7cb596c7522bdf74cf885722bbf039c2938114337c6bd0e1baccaa
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 43.27 / 71.64 |
| Market Cap | $46.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 514.63 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.756 / 0.362 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8868 / 1.5719 / 0.564 |
| Primary 0.45d Spread / OI / DTE | 10.79% / 113 / 48 |
| 25d Skew Norm / 5d Delta | 0.1449 / N/A |
| 25d Call Wing (Spread / OI) | 11.59% / 378.0 |
| 25d Put Wing (Spread / OI) | 9.67% / 373.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.09 | 28.47% | 1.0 | 0.5548 | 13.54% | 0.1106 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[COHR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1022.38 sits 98% above current price $514.63 for LITE (26 analysts)
- **[medium] `options_skew_extreme`:** LITE 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** LITE price up 8.0% with lower than average volume (2.58M vs 4.80M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
