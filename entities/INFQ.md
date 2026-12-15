---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -57.86
quant_composite_score: 21.07
market_cap: 1904999277.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.07
s5_sv_pct: 47.27
s5_dtc: 4.02
s5_pc_vol: 0.156
s5_em_5d_pct: 13.68
s5_div: 0.04
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: eabfcab9faf69816ff6734737336f9b869a74fb2a6c875d2c17892b6dc810e0e
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.86 / 21.07 |
| Market Cap | $1.90B (Sweet Spot $2B-$80B: No) |
| Price | 8.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.333 / 0.894 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0033 / 1.1325 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 20.69% / 8964 / 31 |
| 25d Skew Norm / 5d Delta | 0.0614 / 0.1118 |
| 25d Call Wing (Spread / OI) | 35.29% / 3414.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 1825.0 |
| Risk Note |  | convexity_gate: spread 20.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.90%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-22 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=68 B=53 C=45 fin={'total': 46, 'adjusted': 41, 'data_coverage': 0.8, 'sub_scores': {'revenue_growth_20': 10, 'margin_profile_20': 8, 'balance_sheet_20': 20, 'cash_liquidity_20': 8, 'profitability_20': 0}, 'gap_bands': ['operating_margin']} mc=1714967166 kill=25% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.07 | 47.27% | 4.02 | 0.1561 | 13.68% | 0.0397 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 113% above INFQ's recorded price of $8.48 (7 analysts)
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,673 contracts, 21% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** INFQ sentiment reads bullish (0.06) while the share price fell 5.6% on Dec 10
<!-- STAGE5_END -->
