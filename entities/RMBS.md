---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 63.73
quant_composite_score: 81.87
market_cap: 10104507600.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.9
s5_sv_pct: 46.34
s5_dtc: 2.57
s5_pc_vol: 1.125
s5_em_5d_pct: 8.04
s5_div: -0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 7cf9741c4392c3e1c52f0e5c51b1fd5aa29f7f9ead2d5b80c2e1a840f9bb1746
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.73 / 81.87 |
| Market Cap | $10.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.35 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.731 / 0.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6795 / 0.6846 / 0.993 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 193 / 57 |
| 25d Skew Norm / 5d Delta | 0.0062 / -0.0269 |
| 25d Call Wing (Spread / OI) | 41.86% / 227.0 |
| 25d Put Wing (Spread / OI) | 32.91% / 68.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9722 chars / No |
| Primary Risk | No dilution, churn, or inventory stall detected. Strong fundamentals and clear AI tailwinds support bullish thesis. |
| Tribunal Summary | Bull trap risk is low. Financials are pristine with record results. Main risk is valuation or macro tariff impact on intl revenue (84%), but no fundamental deterioration or dilution signals present. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]], [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.9 | 46.34% | 2.57 | 1.1252 | 8.04% | -0.0281 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 53% above RMBS's recorded price of $94.35 (7 analysts)
- **[medium] `price_sentiment_divergence`:** RMBS price down 2.5% with significantly lower volume (395.03K vs 1.47M average, 0.3x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** RMBS shows unusual volume drop: 395.03K vs 1.47M average (0.3x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
