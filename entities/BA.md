---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -43.6
quant_composite_score: 28.2
market_cap: 132529327966.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.07
s5_sv_pct: 34.36
s5_dtc: 2.22
s5_pc_vol: 4.525
s5_em_5d_pct: 4.47
s5_div: 0.108
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a2bae6aca94f8221c9bbe9a6ba5d75266562faae1319ecfd96d3e1e5403fa6b3
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.60 / 28.20 |
| Market Cap | $132.53B (Sweet Spot $2B-$80B: No) |
| Price | 167.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.213 / 0.611 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3370 / 0.2917 / 1.155 |
| Primary 0.45d Spread / OI / DTE | 96.06% / 2 / 49 |
| 25d Skew Norm / 5d Delta | -0.0039 / -0.1788 |
| 25d Call Wing (Spread / OI) | 46.99% / 2.0 |
| 25d Put Wing (Spread / OI) | 59.21% / 0.0 |
| Risk Note |  | convexity_gate: spread 96.1%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.07 | 34.36% | 2.22 | 4.5253 | 4.47% | 0.1076 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.04 was 34% above BA's $173.57 price on Dec 4 (27 analysts)
- **[high] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 100th percentile of its 1-year range (4.53): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 95th percentile of its 1-year range (1.30): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
