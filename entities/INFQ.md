---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 25.56
quant_composite_score: 62.78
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
s5_d30: 4.91
s5_sv_pct: 37.42
s5_dtc: 4.58
s5_pc_vol: 0.163
s5_em_5d_pct: 14.02
s5_div: 0.334
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 371ec755dbe3ac20b0564f33e40029712da4d3f690aeb9a319691284fdc0bc46
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 25.56 / 62.78 |
| Market Cap | $1.60B (Sweet Spot $2B-$80B: No) |
| Price | 7.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.675 / 0.453 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0781 / 1.3582 / 0.794 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 192.73% / 0.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -17, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.91 | 37.42% | 4.58 | 0.163 | 14.02% | 0.3341 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[high] `analyst_called_it`:** INFQ rose 44.8% over the 5 sessions to Dec 2. BTIG raised its price target to $25 on Sep 25, 60 days before the move began. Of the 2 firms that published a price target on INFQ in the 90 days before the move, 1 had revised upward, 0 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 sat 97% above INFQ's price of $9.18 when this signal was computed (7 analysts)
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,345 contracts, 21% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
