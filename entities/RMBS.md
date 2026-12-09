---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 74.58
quant_composite_score: 87.29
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
s5_d30: -18.55
s5_sv_pct: 51.88
s5_dtc: 2.52
s5_pc_vol: 0.112
s5_em_5d_pct: 10.79
s5_div: -0.119
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ab9f4d6651e892ff4cbb2805af3bb9d2350f743a237d2f68aadb73f5b367d06c
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 74.58 / 87.29 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.871 / 0.052 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7174 / 0.9805 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 46.73% / 90 / 37 |
| 25d Skew Norm / 5d Delta | 0.2398 / N/A |
| 25d Call Wing (Spread / OI) | 87.64% / 98.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 281.0 |
| Risk Note |  | convexity_gate: spread 46.7%; OI 90 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.55 | 51.88% | 2.52 | 0.1124 | 10.79% | -0.1188 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 84% above RMBS's recorded price of $78.53 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RMBS surged to 147% of volume, well above its 20-day avg of 17%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RMBS surged to 140% of volume, well above its 20-day avg of 16%

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
