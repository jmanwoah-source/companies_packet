---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 64.74
quant_composite_score: 82.37
market_cap: 8857910160.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 55.93
s5_dtc: 3.22
s5_pc_vol: 0.308
s5_em_5d_pct: 10.03
s5_div: 0.025
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 68d6655199f72f16f809521344666608041ff09f2e901d2aa20a22b1652e8f75
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.74 / 82.37 |
| Market Cap | $8.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 82.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.746 / 0.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6600 / 1.0261 / 0.643 |
| Primary 0.45d Spread / OI / DTE | 31.78% / 582 / 29 |
| 25d Skew Norm / 5d Delta | 0.1405 / 0.1103 |
| 25d Call Wing (Spread / OI) | 64.00% / 706.0 |
| 25d Put Wing (Spread / OI) | 46.62% / 239.0 |
| Risk Note |  | convexity_gate: spread 31.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 46, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 55.93% | 3.22 | 0.308 | 10.03% | 0.0255 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ALAB]]

### PRO Anomalies
- **[medium] `mention_anomaly`:** RMBS experiencing significant mention volume spike: 23 mentions (2.1σ above its recent baseline)
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 65% above RMBS's recorded price of $87.92 (7 analysts)
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bearish (-0.18) while the share price rose 7.5% on Dec 16

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
