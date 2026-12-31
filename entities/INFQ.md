---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -41.37
quant_composite_score: 29.32
market_cap: 2117671405.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.97
s5_sv_pct: 49.37
s5_dtc: 2.79
s5_pc_vol: 0.253
s5_em_5d_pct: 12.37
s5_div: -0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 566560a0350e3b96c4737c7da86295c59cca2ba48bb3234abfdf584d9a04bbda
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -41.37 / 29.32 |
| Market Cap | $2.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.418 / 0.792 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8627 / 1.0191 / 0.847 |
| Primary 0.45d Spread / OI / DTE | 24.00% / 81 / 50 |
| 25d Skew Norm / 5d Delta | -0.0501 / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 91.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 96.0 |
| Risk Note |  | convexity_gate: spread 24.0%; OI 81 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.97 | 49.37% | 2.79 | 0.2528 | 12.37% | -0.0443 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $17.88 was 98% above INFQ's recorded price of $9.00 (8 analysts)
- **[medium] `sentiment_price_divergence`:** INFQ sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 30
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,669 contracts, 19% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
