---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 65.27
quant_composite_score: 82.64
market_cap: 8312791520.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.4
s5_sv_pct: 47.25
s5_dtc: 3.22
s5_pc_vol: 0.156
s5_em_5d_pct: 10.45
s5_div: -0.296
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c831a75bcc7b1a5eea1ca8dbbd4a66536e82689a7553e4105dfd1f9a5ce516c3
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 65.27 / 82.64 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.663 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7443 / 0.9926 / 0.750 |
| Primary 0.45d Spread / OI / DTE | 32.73% / 179 / 36 |
| 25d Skew Norm / 5d Delta | 0.0953 / N/A |
| 25d Call Wing (Spread / OI) | 55.42% / 88.0 |
| 25d Put Wing (Spread / OI) | 58.06% / 278.0 |
| Risk Note |  | convexity_gate: spread 32.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.72%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9722 chars / No |
| Primary Risk | No dilution, churn, or inventory stall detected. Strong fundamentals and clear AI tailwinds support bullish thesis. |
| Tribunal Summary | Bull trap risk is low. Financials are pristine with record results. Main risk is valuation or macro tariff impact on intl revenue (84%), but no fundamental deterioration or dilution signals present. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.4 | 47.25% | 3.22 | 0.1559 | 10.45% | -0.2965 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 77% above RMBS's recorded price of $81.94 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RMBS surged to 162% of volume, well above its 20-day avg of 17%
- **[medium] `options_skew_extreme`:** RMBS 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
