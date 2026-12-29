---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 81.24
quant_composite_score: 90.62
market_cap: 34402143750.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.54
s5_sv_pct: 41.51
s5_dtc: 3.07
s5_pc_vol: 2.771
s5_em_5d_pct: 10.1
s5_div: 0.302
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 9a3b5b8b88f17062666f9f9517cf119488ef81cb140e26ee0a17de42c4cbf10e
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.24 / 90.62 |
| Market Cap | $34.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 220.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.981 / 0.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7756 / 0.8613 / 0.900 |
| Primary 0.45d Spread / OI / DTE | 12.97% / 12 / 52 |
| 25d Skew Norm / 5d Delta | 0.0303 / -0.0300 |
| 25d Call Wing (Spread / OI) | 25.00% / 8.0 |
| 25d Put Wing (Spread / OI) | 23.21% / 5020.0 |
| Risk Note |  | convexity_gate: OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 29, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.47%), QTUM (1.07%), SMH (1.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 20% / +5.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | No evidence of dilution, churn, margin compression, or guidance cuts. Inventory normalization cited as positive. No thesis-breaking red flags. |
| Tribunal Summary | Strong AI-driven growth (70% YoY) and >60% AI revenue mix support bullish thesis. Customer concentration is acknowledged but stable. Inventory build is balanced (50/50). No dilution or churn risks identified in transcript or 10-K. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.54 | 41.51% | 3.07 | 2.7714 | 10.1% | 0.3019 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 65% above TER's recorded price of $228.06 (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** TER put/call volume ratio reached the 96th percentile of its 1-year range (2.77): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** TER price up 3.5% with significantly lower volume (0 vs 3.13M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
