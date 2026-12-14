---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -51.69
quant_composite_score: 24.15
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
s5_d30: -4.01
s5_sv_pct: 49.69
s5_dtc: 4.02
s5_pc_vol: 0.611
s5_em_5d_pct: 13.75
s5_div: -0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: d626bb4e8dd74ddf3615c396da2a37effeecafdb8b60e068a134632372fa8de6
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.69 / 24.15 |
| Market Cap | $1.90B (Sweet Spot $2B-$80B: No) |
| Price | 8.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.389 / 0.876 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0013 / 1.1366 / 0.881 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 2404 / 32 |
| 25d Skew Norm / 5d Delta | -0.0528 / -0.1174 |
| 25d Call Wing (Spread / OI) | 28.57% / 3395.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 1787.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 49.69% | 4.02 | 0.6108 | 13.75% | -0.0146 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 115% above INFQ's recorded price of $8.42 (7 analysts)
- **[medium] `sentiment_price_divergence`:** INFQ sentiment reads bullish (0.06) while the share price fell 5.6% on Dec 10
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,673 contracts, 19% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
