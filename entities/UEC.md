---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -29.62
quant_composite_score: 35.19
market_cap: 3013154763.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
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
- tier/neutral
- gate/note_earnings
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 0ddca9c1d33438bfa4d901b84a7a21350f1fe750913f23c2015a8370e062216c
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -29.62 / 35.19 |
| Market Cap | $3.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 6.08 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.415 / 0.674 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8377 / 0.8321 / 1.007 |
| Primary 0.45d Spread / OI / DTE | 11.38% / 1833 / 39 |
| 25d Skew Norm / 5d Delta | -0.0560 / -0.0463 |
| 25d Call Wing (Spread / OI) | 14.29% / 5993.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 1533.0 |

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
