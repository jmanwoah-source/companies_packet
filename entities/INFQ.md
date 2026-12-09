---
ticker: INFQ
name: "Infleqtion Inc"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -48.22
quant_composite_score: 25.89
market_cap: 2079209425.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.44
s5_sv_pct: 50.74
s5_dtc: 4.58
s5_pc_vol: 0.706
s5_em_5d_pct: 14.3
s5_div: -0.031
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: 9c30aa3c9f778b2005997dd54b4b63e2d3af2b5b274ea9aef0bb38d9b3b7936d
---

# Infleqtion Inc (INFQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.22 / 25.89 |
| Market Cap | $2.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.19 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.389 / 0.836 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0115 / 1.1514 / 0.878 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 9068 / 37 |
| 25d Skew Norm / 5d Delta | 0.0646 / -0.0910 |
| 25d Call Wing (Spread / OI) | 54.55% / 7823.0 |
| 25d Put Wing (Spread / OI) | 94.74% / 1788.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IONQ]], [[QBTS]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 50.74% | 4.58 | 0.706 | 14.3% | -0.0308 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.14 was 104% above INFQ's recorded price of $8.86 (7 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on INFQ surged to 127% of volume, well above its 20-day avg of 18%
- **[medium] `options_oi_wall_concentration`:** INFQ has a large put open-interest wall at the $10 strike for 2027-01-15: 10,654 contracts, 19% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
