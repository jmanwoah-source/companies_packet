---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 43.52
quant_composite_score: 71.76
market_cap: 57342791670.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.86
s5_sv_pct: 37.06
s5_dtc: 1.8
s5_pc_vol: 0.787
s5_em_5d_pct: 9.14
s5_div: 0.018
s5_wc_mat: 0.735
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ddb0d3b49d623b5fd34f8d55f65fcb9ae3daeb6441af10659b0fb2b6389dff51
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.52 / 71.76 |
| Market Cap | $57.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 632.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.731 / 0.334 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7028 / 0.7601 / 0.925 |
| Primary 0.45d Spread / OI / DTE | 35.47% / 69 / 52 |
| 25d Skew Norm / 5d Delta | 0.0919 / 0.0310 |
| 25d Call Wing (Spread / OI) | 68.30% / 47.0 |
| 25d Put Wing (Spread / OI) | 12.12% / 133.0 |
| Risk Note |  | convexity_gate: spread 35.5%; OI 69 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.86 | 37.06% | 1.8 | 0.7874 | 9.14% | 0.0181 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AAOI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1027.07 was 62% above LITE's recorded price of $633.54 (25 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LITE surged to 34% of volume, well above its 20-day avg of 18%
- **[medium] `sentiment_price_divergence`:** LITE sentiment reads bullish (0.31) while the share price fell 1.8% on Dec 24

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
