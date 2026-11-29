---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 16.96
quant_composite_score: 58.48
market_cap: 2963596297.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 32.64
s5_dtc: 6.23
s5_pc_vol: 0.159
s5_em_5d_pct: 11.96
s5_div: 0.321
s5_wc_mat: 0.734
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: 2f2feb383a50a2c54fdf72e51d00695952afb8ed3cf4e7102a968318006623d1
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.96 / 58.48 |
| Market Cap | $2.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.98 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.539 / 0.394 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-09 (days: 11, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: URA (4.09%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 32.64% | 6.23 | 0.159 | 11.96% | 0.3207 | 0.734 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.66 sits 161% above current price $5.98 for UEC (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** UEC put/call volume ratio fell to the 4th percentile of its 1-year range (0.16): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** UEC price up 5.1% with lower than average volume (6.48M vs 9.70M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
