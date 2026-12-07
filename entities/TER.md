---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 92.32
quant_composite_score: 96.16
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
s5_d30: 0.0
s5_sv_pct: 41.54
s5_dtc: 1.63
s5_pc_vol: 0.849
s5_em_5d_pct: 11.07
s5_div: 0.06
s5_wc_mat: null
s5_updated: "2026-12-07"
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
wiki_state_hash: 8fec8b2b5d280f84e017be40bbadcd17c4fd19366857bcd11c1dc976d52888f2
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 92.32 / 96.16 |
| Market Cap | $36.78B (Sweet Spot $2B-$80B: Yes) |
| Price | 235.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.404 / 0.035 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8135 / 1.0802 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 39.57% / 2 / 46 |
| 25d Skew Norm / 5d Delta | 0.0749 / -0.0300 |
| 25d Call Wing (Spread / OI) | 73.68% / 0.0 |
| 25d Put Wing (Spread / OI) | 48.65% / 0.0 |
| Risk Note |  | convexity_gate: spread 39.6%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 41.54% | 1.63 | 0.8487 | 11.07% | 0.0599 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 was 67% above TER's recorded price of $235.60 (16 analysts)
- **[medium] `options_skew_extreme`:** TER 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** TER sentiment reads bullish (0.25) while the share price fell 3.1% on Dec 2

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
