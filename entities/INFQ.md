---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -60.74
quant_composite_score: 19.63
market_cap: 2117671405.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 47.18
s5_dtc: 2.79
s5_pc_vol: 4.094
s5_em_5d_pct: 11.75
s5_div: -0.009
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 7b8a96414e288e9a37136cf34922f1ba28f0e9713de3b5e0f5e33f5a354c6e32
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.74 / 19.63 |
| Market Cap | $2.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.338 / 0.937 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8751 / 1.0745 / 0.814 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 80 / 52 |
| 25d Skew Norm / 5d Delta | 0.0166 / 0.0933 |
| 25d Call Wing (Spread / OI) | 129.41% / 90.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 26.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 80 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.15%)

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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 47.18% | 2.79 | 4.0939 | 11.75% | -0.0086 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QUBT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $17.88 was 97% above INFQ's recorded price of $9.04 (8 analysts)
- **[medium] `sentiment_price_divergence`:** INFQ sentiment reads bullish (0.33) while the share price fell 3.4% on Dec 28
- **[high] `options_pc_ratio_extreme`:** INFQ put/call volume ratio reached the 100th percentile of its 1-year range (4.09): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
