---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -57.36
quant_composite_score: 21.32
market_cap: 3013154763.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 41.63
s5_dtc: 6.23
s5_pc_vol: 0.44
s5_em_5d_pct: 11.62
s5_div: -0.172
s5_wc_mat: 0.734
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: c4af028c60b9434208ddb2092d3ab5db473ea10a305af3f33e9a29c16aa925cb
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.36 / 21.32 |
| Market Cap | $3.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 6.08 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.230 / 0.785 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 58.06% / 3741.0 |
| 25d Put Wing (Spread / OI) | 55.56% / 1593.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: URA (4.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 41.63% | 6.23 | 0.4395 | 11.62% | -0.1723 | 0.734 |

### PRO Anomalies
- **[high] `earnings_upcoming`:** Uranium Energy Corp (UEC) reports earnings on 2026-12-10 (before open). Estimated EPS: $-0.05 (Q1 2027)
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.66 was 159% above UEC's recorded price of $6.03 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on UEC surged to 68% of volume, well above its 20-day avg of 20%

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
