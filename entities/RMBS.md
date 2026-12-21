---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 73.08
quant_composite_score: 86.54
market_cap: 10438647120.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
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
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ac684bf719e65f25304384930a971c2a21cab3f7b6a9411699391569ea5bffdc
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.08 / 86.54 |
| Market Cap | $10.44B (Sweet Spot $2B-$80B: Yes) |
| Price | 97.47 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.914 / 0.123 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7066 / 1.0498 / 0.673 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 118 / 60 |
| 25d Skew Norm / 5d Delta | 0.0651 / 0.1109 |
| 25d Call Wing (Spread / OI) | 55.07% / 223.0 |
| 25d Put Wing (Spread / OI) | 44.66% / 166.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.04%)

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
