---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -70.65
quant_composite_score: 14.67
market_cap: 2362018106.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.7
s5_sv_pct: 38.6
s5_dtc: 4.02
s5_pc_vol: 0.163
s5_em_5d_pct: 13.4
s5_div: -0.048
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 75a7264756acfce279d59b6f590a83990bf52125dcc4c9fdb0dce7e82530cbe2
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.65 / 14.67 |
| Market Cap | $2.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.268 / 1.016 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9260 / 1.1915 / 0.777 |
| Primary 0.45d Spread / OI / DTE | 24.39% / 64 / 60 |
| 25d Skew Norm / 5d Delta | -0.0077 / 0.0270 |
| 25d Call Wing (Spread / OI) | 35.29% / 64.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 51.0 |
| Risk Note |  | convexity_gate: spread 24.4%; OI 64 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.98%)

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.7 | 38.6% | 4.02 | 0.1627 | 13.4% | -0.0484 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $17.88 was 79% above INFQ's recorded price of $9.95 (8 analysts)
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,672 contracts, 21% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** INFQ price up 13.8% with significantly lower volume (0 vs 10.68M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
