---
ticker: ESE
name: "ESCO Technologies Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 60.49
quant_composite_score: 80.24
market_cap: 5863141488.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 53.51
s5_dtc: 2.35
s5_pc_vol: null
s5_em_5d_pct: 3.99
s5_div: null
s5_wc_mat: 0.476
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 2cac61e51c4de4590a08b7925ced7ca47cf60eea6a34e0e06697c1bb5f9e2417
---

# ESCO Technologies Inc. (ESE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.49 / 80.24 |
| Market Cap | $5.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 226.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.761 / 0.166 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3506 / 0.3101 / 1.131 |
| Primary 0.45d Spread / OI / DTE | 40.39% / 0 / 53 |
| 25d Skew Norm / 5d Delta | 0.0739 / 0.0523 |
| 25d Call Wing (Spread / OI) | 113.29% / 0.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 53.51% | 2.35 | None | 3.99% | None | 0.476 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ESE 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.20 was 44% above ESE's recorded price of $226.31 (5 analysts)
- **[medium] `options_skew_extreme`:** ESE 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-30, mat=0.476)
- [MODIFIED] This Form 10 K, including Item 1, Business, Item 2, Properties, Item 3, Legal Proceedings, Item 7, Management’s Discussion and Analysis of Financial Condition and Results of Operations, and Item 7A, Q
- [MODIFIED] Sales to the U.S. Government and its prime contractors and subcontractors represent a significant portion of our business. In 2026, approximately 25% of our revenues were generated from sales to the U
<!-- STAGE5_END -->
