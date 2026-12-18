---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 75.19
quant_composite_score: 87.59
market_cap: 8857910160.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 52.9
s5_dtc: 3.22
s5_pc_vol: 0.212
s5_em_5d_pct: 9.69
s5_div: 0.027
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4b30d3ce36ec6482cfa4f51827a41c0e699dc31ec6d70dac04a7607a63bedfc4
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.19 / 87.59 |
| Market Cap | $8.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.853 / 0.022 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6258 / 1.0623 / 0.589 |
| Primary 0.45d Spread / OI / DTE | 4.38% / 156 / 28 |
| 25d Skew Norm / 5d Delta | 0.0331 / N/A |
| 25d Call Wing (Spread / OI) | 14.81% / 707.0 |
| 25d Put Wing (Spread / OI) | 64.22% / 63.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 45, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 52.9% | 3.22 | 0.2118 | 9.69% | 0.0272 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALAB]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** RMBS rose 22.7% over the 5 sessions to Dec 17. Mehdi Hosseini at Susquehanna raised its price target to $103 on Oct 27, 44 days before the move began. Of the 3 firms that published a price target on RMBS in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 51% above RMBS's recorded price of $95.55 (7 analysts)
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bearish (-0.33) while the share price rose 8.7% on Dec 17

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
