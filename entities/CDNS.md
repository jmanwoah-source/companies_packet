---
ticker: CDNS
name: "Cadence Design Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -22.85
quant_composite_score: 38.58
market_cap: 76721855980.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.74
s5_sv_pct: 34.09
s5_dtc: 2.99
s5_pc_vol: 1.775
s5_em_5d_pct: 6.05
s5_div: 0.129
s5_wc_mat: 0.842
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 18da8a3b04436e26b07f920e32b6605a51f6a4205dd0df10587f223c79d6f166
---

# Cadence Design Systems, Inc. (CDNS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.85 / 38.58 |
| Market Cap | $76.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 279.62 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.469 / 0.667 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4551 / 0.6674 / 0.682 |
| Primary 0.45d Spread / OI / DTE | 18.54% / 26 / 52 |
| 25d Skew Norm / 5d Delta | 0.0637 / 0.0042 |
| 25d Call Wing (Spread / OI) | 47.33% / 98.0 |
| 25d Put Wing (Spread / OI) | 43.14% / 180.0 |
| Risk Note |  | convexity_gate: OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (2.31%), QTUM (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SNPS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.74 | 34.09% | 2.99 | 1.7754 | 6.05% | 0.1294 | 0.842 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $409.28 was 47% above CDNS's recorded price of $278.42 (24 analysts)
- **[medium] `volume_drop_anomaly`:** CDNS shows unusual volume drop: 1.09M vs 2.49M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentisense_score_3std_deviation`:** CDNS SentiSense Score is significantly below, 3.4 standard deviations below baseline (current: -42.28, baseline: 8.39)

### SEC Item 1A Risk Diff (10-Q 2026-10-28, mat=0.842)
- [MODIFIED] Our operations and financial results are subject to various risks and uncertainties, including those described in the “Risk Factors” sections in our Annual Report and this Quarterly Report, that could
- [ADDED] We are subject to governmental export and import controls that subject us to liability and impair our ability to compete in global markets as well as a variety of other laws and regulations. We must c
<!-- STAGE5_END -->
