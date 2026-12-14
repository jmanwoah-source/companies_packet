---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 53.12
quant_composite_score: 76.56
market_cap: 49508983890.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 47.99
s5_sv_pct: 45.68
s5_dtc: 3.01
s5_pc_vol: 0.085
s5_em_5d_pct: 3.78
s5_div: -0.167
s5_wc_mat: 0.981
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: d4d1a221176237754cb5977beece7f634f86a50b7e139a5a483054bd2733c31e
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.12 / 76.56 |
| Market Cap | $49.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 265.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.623 / 0.120 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2866 / 0.2432 / 1.179 |
| Primary 0.45d Spread / OI / DTE | 26.67% / 238 / 32 |
| 25d Skew Norm / 5d Delta | 0.0429 / -0.0073 |
| 25d Call Wing (Spread / OI) | 35.62% / 825.0 |
| 25d Put Wing (Spread / OI) | 51.85% / 210.0 |
| Risk Note |  | convexity_gate: spread 26.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.15%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 47.99 | 45.68% | 3.01 | 0.0847 | 3.78% | -0.1668 | 0.981 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 1st percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[high] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 1st percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 60% of volume, well above its 20-day avg of 16%

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
