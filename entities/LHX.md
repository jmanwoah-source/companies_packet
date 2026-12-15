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
s5_d30: 95.91
s5_sv_pct: 51.56
s5_dtc: 3.01
s5_pc_vol: 1.77
s5_em_5d_pct: 3.71
s5_div: -0.4
s5_wc_mat: 0.981
s5_updated: "2026-12-15"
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
wiki_state_hash: 8d5f81b45d71c0833eca928a6fa6fb955a6f7ca66e603b5ac7dbf61eee1a933c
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
| IV 45d / RV 20d / Vol Ratio | 0.2813 / 0.2432 / 1.157 |
| Primary 0.45d Spread / OI / DTE | 47.27% / 236 / 31 |
| 25d Skew Norm / 5d Delta | 0.0224 / -0.0114 |
| 25d Call Wing (Spread / OI) | 41.67% / 825.0 |
| 25d Put Wing (Spread / OI) | 33.85% / 211.0 |
| Risk Note |  | convexity_gate: spread 47.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.15%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 95.91 | 51.56% | 3.01 | 1.7696 | 3.71% | -0.4 | 0.981 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 97th percentile of its 1-year range (1.77): put activity is unusually heavy relative to this stock's own history.
- **[high] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 1st percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 60% of volume, well above its 20-day avg of 16%

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
