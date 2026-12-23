---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 78.18
quant_composite_score: 89.09
market_cap: 10438647120.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 35.33
s5_sv_pct: 59.38
s5_dtc: 3.22
s5_pc_vol: 0.4
s5_em_5d_pct: 9.14
s5_div: 0.013
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a56e1559cbc2a14d8252bb8005e196ad16b50d255801ceb2ab9592893cd0aab2
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.18 / 89.09 |
| Market Cap | $10.44B (Sweet Spot $2B-$80B: Yes) |
| Price | 97.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.953 / 0.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7007 / 0.7933 / 0.883 |
| Primary 0.45d Spread / OI / DTE | 34.39% / 226 / 58 |
| 25d Skew Norm / 5d Delta | 0.0291 / -0.0040 |
| 25d Call Wing (Spread / OI) | 54.55% / 561.0 |
| 25d Put Wing (Spread / OI) | 53.21% / 166.0 |
| Risk Note |  | convexity_gate: spread 34.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]], [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 35.33 | 59.38% | 3.22 | 0.4 | 9.14% | 0.013 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.14 was 52% above RMBS's recorded price of $95.07 (7 analysts)
- **[medium] `analyst_called_it`:** RMBS rose 20.7% over the 5 sessions to Dec 21. Mehdi Hosseini at Susquehanna raised its price target to $103 on Oct 27, 48 days before the move began. Of the 3 firms that published a price target on RMBS in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_called_it`:** RMBS rose 22.7% over the 5 sessions to Dec 17. Mehdi Hosseini at Susquehanna raised its price target to $103 on Oct 27, 44 days before the move began. Of the 3 firms that published a price target on RMBS in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
