---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -60.87
quant_composite_score: 19.56
market_cap: 3013154763.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 38.29
s5_dtc: 6.23
s5_pc_vol: 0.366
s5_em_5d_pct: 11.75
s5_div: -0.114
s5_wc_mat: 0.734
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: f10ded100d133f29ff39f078a32a5c79e42fdd48ba004a0c2cd0fda01988fc67
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.87 / 19.56 |
| Market Cap | $3.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 6.08 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.210 / 0.811 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 38 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 10.53% / 1565.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 2, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: URA (4.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 38.29% | 6.23 | 0.3657 | 11.75% | -0.1135 | 0.734 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.66 was 165% above UEC's recorded price of $5.91 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on UEC surged to 191% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** UEC price down 2.8% with significantly lower volume (0 vs 10.40M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-09-29, mat=0.734)
- [MODIFIED] An investment in the shares of our common stock or other securities is subject to risks inherent in our businesses and the industries in which we operate. We describe below certain risks and uncertain
- [MODIFIED] Our operations are capital intensive and we will require significant additional financing to continue with our exploration, pre-extraction and extraction activities on our existing projects and to acq
<!-- STAGE5_END -->
