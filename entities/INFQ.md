---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 63.12
quant_composite_score: 81.56
market_cap: 2079209425.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 34.18
s5_sv_pct: 54.48
s5_dtc: 4.58
s5_pc_vol: 0.078
s5_em_5d_pct: 14.91
s5_div: 0.302
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: e4b7c288c4fff3cc1a41ee1ad8fd431a2dca8a4eb4c8d0a547d1f9c4cad4ffc3
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 63.12 / 81.56 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.994 / 0.362 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1255 / 1.4057 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 10 / 49 |
| 25d Skew Norm / 5d Delta | 0.1556 / 0.0316 |
| 25d Call Wing (Spread / OI) | 178.95% / 97.0 |
| 25d Put Wing (Spread / OI) | 146.67% / 0.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -19, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.18 | 54.48% | 4.58 | 0.0782 | 14.91% | 0.3018 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 79% above INFQ's $10.10 price on Dec 4 (7 analysts)
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,344 contracts, 21% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_spike_anomaly`:** INFQ shows unusual volume spike: 22.22M vs 9.14M average (2.4x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
