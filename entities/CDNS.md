---
ticker: CDNS
name: "Cadence Design Systems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -17.09
quant_composite_score: 41.46
market_cap: 76721855980.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 41.04
s5_dtc: 2.99
s5_pc_vol: 0.861
s5_em_5d_pct: 5.71
s5_div: 0.091
s5_wc_mat: 0.842
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 5e151bba44bd7c61d5a06756f59c28880a908527fedf883b425912aa0d4652ff
---

# Cadence Design Systems, Inc. (CDNS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.09 / 41.46 |
| Market Cap | $76.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 279.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.520 / 0.667 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4543 / 0.6786 / 0.669 |
| Primary 0.45d Spread / OI / DTE | 24.75% / 26 / 53 |
| 25d Skew Norm / 5d Delta | 0.0790 / -0.0412 |
| 25d Call Wing (Spread / OI) | 44.96% / 98.0 |
| 25d Put Wing (Spread / OI) | 32.10% / 176.0 |
| Risk Note |  | convexity_gate: spread 24.7%; OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (2.31%), QTUM (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SNPS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 41.04% | 2.99 | 0.8612 | 5.71% | 0.0906 | 0.842 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $409.28 was 46% above CDNS's recorded price of $279.62 (24 analysts)
- **[medium] `volume_drop_anomaly`:** CDNS shows unusual volume drop: 1.09M vs 2.49M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentisense_score_3std_deviation`:** CDNS SentiSense Score is significantly below, 3.4 standard deviations below baseline (current: -42.28, baseline: 8.39)

### SEC Item 1A Risk Diff (10-Q 2026-10-28, mat=0.842)
- [MODIFIED] Our operations and financial results are subject to various risks and uncertainties, including those described in the “Risk Factors” sections in our Annual Report and this Quarterly Report, that could
- [ADDED] We are subject to governmental export and import controls that subject us to liability and impair our ability to compete in global markets as well as a variety of other laws and regulations. We must c
<!-- STAGE5_END -->
