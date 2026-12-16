---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 80.47
quant_composite_score: 90.23
market_cap: 8857910160.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.31
s5_sv_pct: 58.13
s5_dtc: 3.22
s5_pc_vol: 0.135
s5_em_5d_pct: 9.97
s5_div: 0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 40876235a6817233627e5889cd94ea984772471c600a74eab71a8d6d8427fa72
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.47 / 90.23 |
| Market Cap | $8.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.966 / 0.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7247 / 0.9960 / 0.728 |
| Primary 0.45d Spread / OI / DTE | 13.95% / 201 / 30 |
| 25d Skew Norm / 5d Delta | -0.0458 / -0.0760 |
| 25d Call Wing (Spread / OI) | 59.34% / 2012.0 |
| 25d Put Wing (Spread / OI) | 42.96% / 329.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.84%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9722 chars / No |
| Primary Risk | No dilution, churn, or inventory stall detected. Strong fundamentals and clear AI tailwinds support bullish thesis. |
| Tribunal Summary | Bull trap risk is low. Financials are pristine with record results. Main risk is valuation or macro tariff impact on intl revenue (84%), but no fundamental deterioration or dilution signals present. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.31 | 58.13% | 3.22 | 0.1351 | 9.97% | 0.0287 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 77% above RMBS's recorded price of $81.81 (7 analysts)
- **[medium] `price_sentiment_divergence`:** RMBS price up 2.1% with significantly lower volume (0 vs 1.50M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bullish (0.17) while the share price fell 3.1% on Dec 14

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
