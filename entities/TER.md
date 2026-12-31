---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 77.12
quant_composite_score: 88.56
market_cap: 34402143750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.14
s5_sv_pct: 39.15
s5_dtc: 3.07
s5_pc_vol: 1.05
s5_em_5d_pct: 10.17
s5_div: 0.301
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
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
wiki_state_hash: 564e1187750bb93f2c781b5b0ff307571d4ada1c030048c1fe8acad2b3bf9e9d
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.12 / 88.56 |
| Market Cap | $34.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 220.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.887 / 0.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7657 / 0.8179 / 0.936 |
| Primary 0.45d Spread / OI / DTE | 36.17% / 37 / 50 |
| 25d Skew Norm / 5d Delta | 0.1147 / N/A |
| 25d Call Wing (Spread / OI) | 56.55% / 11.0 |
| 25d Put Wing (Spread / OI) | 39.29% / 99.0 |
| Risk Note |  | convexity_gate: spread 36.2%; OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 27, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.14 | 39.15% | 3.07 | 1.0504 | 10.17% | 0.3008 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 73% above TER's recorded price of $217.18 (16 analysts)
- **[medium] `options_pc_ratio_extreme`:** TER put/call volume ratio reached the 98th percentile of its 1-year range (4.32): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** TER price down 3.4% with significantly lower volume (0 vs 3.16M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
