---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 49.54
quant_composite_score: 74.77
market_cap: 62680505708.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 25.6
s5_sv_pct: 38.13
s5_dtc: 1.46
s5_pc_vol: 0.551
s5_em_5d_pct: 9.14
s5_div: 0.229
s5_wc_mat: 0.735
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 20456e405069031e7ac08a94274ee0184b8f4c3b7767ec9372f749c18aa22fbb
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.54 / 74.77 |
| Market Cap | $62.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 691.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.817 / 0.355 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6743 / 0.9117 / 0.740 |
| Primary 0.45d Spread / OI / DTE | 26.34% / 146 / 58 |
| 25d Skew Norm / 5d Delta | 0.1229 / 0.0520 |
| 25d Call Wing (Spread / OI) | 64.59% / 315.0 |
| 25d Put Wing (Spread / OI) | 30.38% / 128.0 |
| Risk Note |  | convexity_gate: spread 26.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.6 | 38.13% | 1.46 | 0.5514 | 9.14% | 0.229 | 0.735 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1027.07 was 62% above LITE's recorded price of $632.87 (25 analysts)
- **[medium] `price_sentiment_divergence`:** LITE price down 8.1% with significantly lower volume (0 vs 3.85M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** LITE rose 26.6% over the 5 sessions to Dec 17. Blayne Curtis at Jefferies raised its price target to $1250 on Oct 20, 51 days before the move began. Of the 9 firms that published a price target on LITE in the 90 days before the move, 4 had revised upward, 3 had revised downward and 2 left targets unchanged.

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
