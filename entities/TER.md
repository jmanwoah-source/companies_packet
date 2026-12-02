---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 68.05
quant_composite_score: 84.02
market_cap: 34809630000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.18
s5_sv_pct: 48.8
s5_dtc: 1.63
s5_pc_vol: 1.493
s5_em_5d_pct: 10.45
s5_div: -0.108
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 04a64fb5ca30dd2c6923bfb7e9f139303ce23762e28290c5b601d2c587db5162
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 68.05 / 84.02 |
| Market Cap | $34.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.96 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.740 / 0.034 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.13%), SMH (0.96%), QTUM (0.92%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-01 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14794 chars / No |
| Primary Risk | No bull traps. Fortress balance sheet, strong AI tailwinds, inventory normalization, no dilution or churn risks. |
| Tribunal Summary | Strong CALL setup. Fortress balance sheet (AltmanZ 14.85), AI-driven revenue >60%, HBM stack height reversal increases test intensity. Inventory normalizing, not stalling. No dilution or customer concentration risks cited. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.18 | 48.8% | 1.63 | 1.493 | 10.45% | -0.1084 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 sits 58% above current price $248.67 for TER (16 analysts)
- **[medium] `options_skew_extreme`:** TER 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** TER price up 5.1% with lower than average volume (2.64M vs 3.63M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- UBS lifts S&P 500 year‑end target to 8,100 while analysts tweak stock forecasts *(sent=0.27586206896551724)*
<!-- STAGE5_END -->
