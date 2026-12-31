---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 72.55
quant_composite_score: 86.28
market_cap: 10104507600.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.97
s5_sv_pct: 49.81
s5_dtc: 2.57
s5_pc_vol: 0.335
s5_em_5d_pct: 9.55
s5_div: -0.128
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 094613cecb9a989ad42626e6bed4f4bd4663a02102611ec5cf5afce0fabba0ba
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.55 / 86.28 |
| Market Cap | $10.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 94.35 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.867 / 0.086 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7202 / 0.6720 / 1.072 |
| Primary 0.45d Spread / OI / DTE | 8.22% / 534 / 50 |
| 25d Skew Norm / 5d Delta | 0.0385 / N/A |
| 25d Call Wing (Spread / OI) | 42.96% / 702.0 |
| 25d Put Wing (Spread / OI) | 12.05% / 71.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 32, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]], [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.97 | 49.81% | 2.57 | 0.3353 | 9.55% | -0.1279 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALAB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 56% above RMBS's recorded price of $92.63 (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** RMBS put/call volume ratio reached the 98th percentile of its 1-year range (2.40): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** RMBS shows unusual volume drop: 670.58K vs 1.37M average (0.5x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
