---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -35.94
quant_composite_score: 32.03
market_cap: 2079209425.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.99
s5_sv_pct: 39.98
s5_dtc: 4.58
s5_pc_vol: 0.68
s5_em_5d_pct: 15.94
s5_div: 0.039
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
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
wiki_state_hash: 173eb1057dc2d4d9895558af3eacf4f4bd6c51faba98db65da847e5e58c3f01c
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.94 / 32.03 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.336 / 0.655 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1282 / 1.1893 / 0.949 |
| Primary 0.45d Spread / OI / DTE | 35.90% / 8981 / 39 |
| 25d Skew Norm / 5d Delta | 0.0622 / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 7832.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 1796.0 |
| Risk Note |  | convexity_gate: spread 35.9% |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.99 | 39.98% | 4.58 | 0.6796 | 15.94% | 0.0387 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 97% above INFQ's recorded price of $9.19 (7 analysts)
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,350 contracts, 21% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_spike_anomaly`:** INFQ shows unusual volume spike: 22.22M vs 9.14M average (2.4x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
