---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 73.34
quant_composite_score: 86.67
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
s5_d30: -10.44
s5_sv_pct: 37.56
s5_dtc: 3.22
s5_pc_vol: 0.483
s5_em_5d_pct: 11.07
s5_div: -0.152
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 00cdb6156232b65c9b4598d1558b1a1243ddd7ae038f1164337ba2d6b7afe4cd
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.34 / 86.67 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.796 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7428 / 0.9867 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 24.56% / 73 / 35 |
| 25d Skew Norm / 5d Delta | 0.0302 / N/A |
| 25d Call Wing (Spread / OI) | 59.05% / 468.0 |
| 25d Put Wing (Spread / OI) | 46.51% / 393.0 |
| Risk Note |  | convexity_gate: spread 24.6%; OI 73 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 52, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 37.56% | 3.22 | 0.4834 | 11.07% | -0.1521 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 86% above RMBS's recorded price of $77.88 (7 analysts)
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bullish (0.20) while the share price fell 5.0% on Dec 10
- **[medium] `price_sentiment_divergence`:** RMBS price down 5.0% with significantly lower volume (0 vs 1.64M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
