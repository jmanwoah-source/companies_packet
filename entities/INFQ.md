---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -49.55
quant_composite_score: 25.23
market_cap: 2079209425.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 39.2
s5_dtc: 4.58
s5_pc_vol: 0.285
s5_em_5d_pct: 15.05
s5_div: 0.022
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 716e15887057feed5f45c3a323c113e968e0f33d0383c77bba3580673827c60d
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.55 / 25.23 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.290 / 0.752 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1114 / 1.1893 / 0.934 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 9047 / 38 |
| 25d Skew Norm / 5d Delta | -0.0037 / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 7869.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 1787.0 |
| Risk Note |  | convexity_gate: spread 35.3% |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 39.2% | 4.58 | 0.2847 | 15.05% | 0.0225 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 100% above INFQ's recorded price of $9.05 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on INFQ surged to 68% of volume, well above its 20-day avg of 18%
- **[medium] `sentiment_price_divergence`:** INFQ sentiment reads bullish (0.56) while the share price fell 1.8% on Dec 7
<!-- STAGE5_END -->
