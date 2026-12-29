---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 68.42
quant_composite_score: 84.21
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
s5_d30: -21.34
s5_sv_pct: 44.03
s5_dtc: 2.57
s5_pc_vol: 2.398
s5_em_5d_pct: 8.8
s5_div: -0.103
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 31082f8348a3c480e39854a15174ddcba98fa3527fb2bb229ece8f8c4e15c269
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.42 / 84.21 |
| Market Cap | $10.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.35 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.851 / 0.139 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6982 / 0.6759 / 1.033 |
| Primary 0.45d Spread / OI / DTE | 14.77% / 224 / 52 |
| 25d Skew Norm / 5d Delta | 0.0580 / 0.0518 |
| 25d Call Wing (Spread / OI) | 40.00% / 696.0 |
| 25d Put Wing (Spread / OI) | 25.64% / 71.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 34, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]], [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.34 | 44.03% | 2.57 | 2.3977 | 8.8% | -0.1028 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 52% above RMBS's recorded price of $95.01 (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** RMBS put/call volume ratio reached the 98th percentile of its 1-year range (2.40): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** RMBS shows unusual volume drop: 670.58K vs 1.37M average (0.5x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
