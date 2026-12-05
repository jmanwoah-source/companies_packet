---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 93.23
quant_composite_score: 96.61
market_cap: 36783050000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.03
s5_sv_pct: 44.89
s5_dtc: 1.63
s5_pc_vol: 0.935
s5_em_5d_pct: 10.72
s5_div: -0.12
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d93dd404a7814fc6f40c41714de4dbaa91ce6990ed5c39b738db08431784b982
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.23 / 96.61 |
| Market Cap | $36.78B (Sweet Spot $2B-$80B: Yes) |
| Price | 235.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.459 / 0.035 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7576 / 1.1962 / 0.633 |
| Primary 0.45d Spread / OI / DTE | 41.91% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0342 / -0.1547 |
| 25d Call Wing (Spread / OI) | 96.39% / 0.0 |
| 25d Put Wing (Spread / OI) | 68.94% / 0.0 |
| Risk Note |  | convexity_gate: spread 41.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.24%), SMH (1.04%), QTUM (0.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | Extreme put skew (98th pctl) signals hedging against downside despite strong AI growth. Inventory normalization (50/50) and thin short wing add execution risk. |
| Tribunal Summary | Strong AI tailwinds and fortress balance sheet (AltmanZ 15.54) support CALL thesis. However, extreme put skew indicates significant institutional hedging or fear of a pullback. Inventory normalization and thin short wing structure increase volatility risk. No specific dilution or churn found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.03 | 44.89% | 1.63 | 0.9352 | 10.72% | -0.1202 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 was 54% above TER's $254.92 price on Dec 4 (16 analysts)
- **[medium] `options_skew_extreme`:** TER 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** TER sentiment reads bullish (0.25) while the share price fell 3.1% on Dec 2

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
