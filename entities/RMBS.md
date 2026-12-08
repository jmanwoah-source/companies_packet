---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 70.84
quant_composite_score: 85.42
market_cap: 8312791520.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.29
s5_sv_pct: 44.4
s5_dtc: 2.52
s5_pc_vol: 1.317
s5_em_5d_pct: 11.0
s5_div: 0.006
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 008f28705a62e2e278915bcb05771182176c6d6a6550b2b49f82348f8b7e1e9b
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.84 / 85.42 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.751 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7353 / 1.0226 / 0.719 |
| Primary 0.45d Spread / OI / DTE | 33.90% / 173 / 38 |
| 25d Skew Norm / 5d Delta | 0.0253 / -0.1494 |
| 25d Call Wing (Spread / OI) | 83.33% / 98.0 |
| 25d Put Wing (Spread / OI) | 54.78% / 281.0 |
| Risk Note |  | convexity_gate: spread 33.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.29 | 44.4% | 2.52 | 1.3173 | 11.0% | 0.0058 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 84% above RMBS's recorded price of $78.47 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RMBS surged to 140% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** RMBS sentiment reads bullish (0.20) while the share price fell 7.7% on Dec 4

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
