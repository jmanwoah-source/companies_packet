---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -13.16
quant_composite_score: 43.42
market_cap: 3013154763.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 50.58
s5_dtc: 6.78
s5_pc_vol: 0.495
s5_em_5d_pct: 11.82
s5_div: 0.009
s5_wc_mat: 0.734
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 696c54b1b05eb9ff6094fb9b91c549fc6290305676a241121d4e885745e1423c
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.16 / 43.42 |
| Market Cap | $3.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 6.08 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.425 / 0.537 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -1, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (4.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 50.58% | 6.78 | 0.4946 | 11.82% | 0.0089 | 0.734 |

### PRO Anomalies
- **[medium] `stock_earnings_reaction_pattern`:** UEC has closed lower after 9 of its last 11 earnings reports.
- **[high] `mentions_3std_deviation`:** UEC Mentions is significantly above, 14.1 standard deviations above baseline (current: 66.00, baseline: 5.41)
- **[medium] `sentisense_score_3std_deviation`:** UEC SentiSense Score is significantly below, 3.3 standard deviations below baseline (current: -28.69, baseline: -0.45)

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
