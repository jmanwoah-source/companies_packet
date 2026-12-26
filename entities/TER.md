---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 78.65
quant_composite_score: 89.32
market_cap: 34402143750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.39
s5_sv_pct: 33.34
s5_dtc: 3.07
s5_pc_vol: 0.339
s5_em_5d_pct: 8.66
s5_div: 0.156
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 98ed9f52acccb6586cb1c6d8de5d447f251d91eb46d1d79345d7b0050fa0fb6b
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.65 / 89.32 |
| Market Cap | $34.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 220.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.924 / 0.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7078 / 0.8646 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 21.20% / 12 / 57 |
| 25d Skew Norm / 5d Delta | 0.0603 / 0.0063 |
| 25d Call Wing (Spread / OI) | 42.94% / 7.0 |
| 25d Put Wing (Spread / OI) | 16.28% / 303.0 |
| Risk Note |  | convexity_gate: spread 21.2%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 32, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.39 | 33.34% | 3.07 | 0.3391 | 8.66% | 0.1564 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 71% above TER's recorded price of $220.35 (16 analysts)
- **[medium] `sentiment_price_divergence`:** TER sentiment reads bullish (0.75) while the share price fell 2.7% on Dec 24
- **[medium] `price_sentiment_divergence`:** TER price down 2.7% with significantly lower volume (1.31M vs 3.18M average, 0.4x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
