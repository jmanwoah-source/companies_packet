---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 30.25
quant_composite_score: 65.12
market_cap: 1595040962.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 53.12
s5_dtc: 4.58
s5_pc_vol: 1.079
s5_em_5d_pct: 13.81
s5_div: 0.355
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1b915267988dd870a921639fd25b63c9756ec3bdadee445742bbf56e77055dc0
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.25 / 65.12 |
| Market Cap | $1.60B (Sweet Spot $2B-$80B: No) |
| Price | 7.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.718 / 0.453 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9524 / 1.2924 / 0.737 |
| Primary 0.45d Spread / OI / DTE | 55.56% / 770 / 46 |
| 25d Skew Norm / 5d Delta | -0.1092 / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 5082.0 |
| 25d Put Wing (Spread / OI) | 57.14% / 808.0 |
| Risk Note |  | convexity_gate: spread 55.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -14, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.72%)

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 53.12% | 4.58 | 1.0792 | 13.81% | 0.3555 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 sits 157% above current price $7.05 for INFQ (7 analysts)
- **[medium] `sentiment_anomaly`:** INFQ showing significant sentiment anomaly: 1.00 (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** INFQ price up 8.6% with lower than average volume (5.16M vs 6.52M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
