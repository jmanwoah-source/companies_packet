---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 45.28
quant_composite_score: 72.64
market_cap: 3013154763.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 28.77
s5_dtc: 6.23
s5_pc_vol: 0.311
s5_em_5d_pct: 12.23
s5_div: -0.13
s5_wc_mat: 0.734
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_earnings
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e3919305b9c5b77e5e9aeac3a9ccd2573bc884a6141c75fccc1e4685da00cf93
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 45.28 / 72.64 |
| Market Cap | $3.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 6.08 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.743 / 0.328 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7944 / 0.8668 / 0.916 |
| Primary 0.45d Spread / OI / DTE | 106.67% / 0 / 46 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 178.57% / 3.0 |
| Risk Note |  | convexity_gate: spread 106.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 3, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: URA (4.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 28.77% | 6.23 | 0.3106 | 12.23% | -0.1302 | 0.734 |

### PRO Anomalies
- **[medium] `earnings_upcoming`:** Uranium Energy Corp (UEC) reports earnings on 2026-12-10 (before open). Estimated EPS: $-0.04 (Q1 2027)
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.66 was 157% above UEC's recorded price of $6.08 (11 analysts)
- **[medium] `options_skew_extreme`:** UEC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
