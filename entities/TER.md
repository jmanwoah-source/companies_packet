---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.2
quant_composite_score: 84.6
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
s5_d30: -46.61
s5_sv_pct: 54.9
s5_dtc: 3.07
s5_pc_vol: 4.322
s5_em_5d_pct: 10.45
s5_div: 0.347
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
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
wiki_state_hash: e05bd93dbb0af9047e5b4c9463e53946cfc2c49a5e024e9cd95102e7e8a07e49
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.20 / 84.60 |
| Market Cap | $34.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 220.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.798 / 0.074 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8125 / 0.8414 / 0.966 |
| Primary 0.45d Spread / OI / DTE | 17.27% / 12 / 51 |
| 25d Skew Norm / 5d Delta | 0.0865 / 0.0262 |
| 25d Call Wing (Spread / OI) | 27.03% / 9.0 |
| 25d Put Wing (Spread / OI) | 13.68% / 74.0 |
| Risk Note |  | convexity_gate: OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 28, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -46.61 | 54.9% | 3.07 | 4.322 | 10.45% | 0.3469 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 71% above TER's recorded price of $220.31 (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** TER put/call volume ratio reached the 98th percentile of its 1-year range (4.32): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** TER price down 3.4% with significantly lower volume (0 vs 3.16M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
