---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 17.96
quant_composite_score: 58.98
market_cap: 2963596297.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 37.36
s5_dtc: 6.23
s5_pc_vol: 0.466
s5_em_5d_pct: 10.24
s5_div: -0.143
s5_wc_mat: 0.734
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 2725a2ebef421f81fad1b49919ec263e5d4dee6c12c287f16602521bbdb057c2
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.96 / 58.98 |
| Market Cap | $2.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.469 / 0.315 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.7045 / 0.9323 / 1.828 |
| Primary 0.45d Spread / OI / DTE | 198.39% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0097 / N/A |
| 25d Call Wing (Spread / OI) | 137.93% / 0.0 |
| 25d Put Wing (Spread / OI) | 194.94% / 0.0 |
| Risk Note |  | convexity_gate: spread 198.4%; OI 0 < 100; IV 170% >= 150% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-09 (days: 6, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: URA (4.09%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 37.36% | 6.23 | 0.4655 | 10.24% | -0.1432 | 0.734 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.66 sat 145% above UEC's price of $6.38 when this signal was computed (11 analysts)
- **[medium] `earnings_upcoming`:** Uranium Energy Corp (UEC) reports earnings on 2026-12-09. Estimated EPS: $-0.04 (Q1 2027)
- **[medium] `options_pc_ratio_extreme`:** UEC put/call volume ratio fell to the 4th percentile of its 1-year range (0.16): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
