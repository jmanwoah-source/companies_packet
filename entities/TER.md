---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 82.69
quant_composite_score: 91.34
market_cap: 38325565000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.34
s5_sv_pct: 47.42
s5_dtc: 2.23
s5_pc_vol: 0.947
s5_em_5d_pct: 9.07
s5_div: 0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
- signal/sympathy_lag
wiki_state_hash: d28b532b645fb23de7cfbde75ea34e474f77e5e6f9410a473bbc54f97d16dc06
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 82.69 / 91.34 |
| Market Cap | $38.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 245.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.022 / 0.020 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7080 / 0.9256 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 34.60% / 9 / 58 |
| 25d Skew Norm / 5d Delta | 0.0629 / 0.0089 |
| 25d Call Wing (Spread / OI) | 72.73% / 13.0 |
| 25d Put Wing (Spread / OI) | 45.76% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.6%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.26%), SMH (1.04%), QTUM (0.98%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 20% / +5.0 |
| 10-K Corpus / Degraded | 14999 chars / No |
| Primary Risk | No evidence of dilution, churn, margin compression, or guidance cuts. Inventory normalization cited as positive. No thesis-breaking red flags. |
| Tribunal Summary | Strong AI-driven growth (70% YoY) and >60% AI revenue mix support bullish thesis. Customer concentration is acknowledged but stable. Inventory build is balanced (50/50). No dilution or churn risks identified in transcript or 10-K. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.34 | 47.42% | 2.23 | 0.9466 | 9.07% | 0.0415 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.81 was 68% above TER's recorded price of $223.92 (16 analysts)
- **[medium] `price_sentiment_divergence`:** TER price down 8.3% with significantly lower volume (0 vs 3.37M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** TER price up 7.4% with significantly lower volume (0 vs 3.15M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
