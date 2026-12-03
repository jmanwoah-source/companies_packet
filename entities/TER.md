---
ticker: TER
name: "Teradyne, Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 84.71
quant_composite_score: 92.36
market_cap: 34809630000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.26
s5_sv_pct: 41.88
s5_dtc: 1.63
s5_pc_vol: 1.896
s5_em_5d_pct: 10.58
s5_div: -0.054
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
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
wiki_state_hash: 03ce4d6159c8dad46451370b7c69b5caf3de73521324693a13ac30fc66f17813
---

# Teradyne, Inc. (TER)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 84.71 / 92.36 |
| Market Cap | $34.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.099 / 0.040 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6902 / 1.2029 / 0.574 |
| Primary 0.45d Spread / OI / DTE | 41.51% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1049 / -0.0840 |
| 25d Call Wing (Spread / OI) | 93.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 66.11% / 0.0 |
| Risk Note |  | convexity_gate: spread 41.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[COHU]], [[FORM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.26 | 41.88% | 1.63 | 1.8964 | 10.58% | -0.0544 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $394.00 sat 63% above TER's price of $241.00 when this signal was computed (16 analysts)
- **[medium] `sentiment_price_divergence`:** TER sentiment reads bullish (0.25) while the share price fell 3.1% on Dec 2
- **[medium] `price_sentiment_divergence`:** TER price down 3.1% with lower than average volume (2.50M vs 3.43M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Teradyne Beats Q3 Estimates on AI Test Demand as Stock Slides 6% *(sent=0.3888888888888889)*
- Caterpillar Records $20.54B Q2 Revenue, Surges 9-12% on AI-Driven Demand *(sent=0.625)*
<!-- STAGE5_END -->
