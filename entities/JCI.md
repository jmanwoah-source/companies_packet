---
ticker: JCI
name: "Johnson Controls International plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -72.33
quant_composite_score: 13.84
market_cap: 86602858000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.88
s5_sv_pct: 44.65
s5_dtc: 1.45
s5_pc_vol: 0.553
s5_em_5d_pct: 5.23
s5_div: 0.021
s5_wc_mat: 0.713
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 3860f92af148137ac61e991f83cf49b4ddbce9e18ce440f1ede73d46276d60dd
---

# Johnson Controls International plc (JCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.33 / 13.84 |
| Market Cap | $86.60B (Sweet Spot $2B-$80B: No) |
| Price | 144.29 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.244 / 1.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3546 / 0.4411 / 0.804 |
| Primary 0.45d Spread / OI / DTE | 7.55% / 582 / 38 |
| 25d Skew Norm / 5d Delta | 0.1842 / 0.1003 |
| 25d Call Wing (Spread / OI) | 21.05% / 563.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 359.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (8.90%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 25% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | No structural kill vector identified; negative share count growth (-3.46%) and positive gross margin expansion (62 bps QoQ) indicate fortress characteristics rather than dilution or margin erosion. |
| Tribunal Summary | The corpus provides no evidence of customer concentration, WIP inventory stalls, or dilution spirals. The engine signals confirm negative share count growth and improving gross margins, which de-risk the thesis against typical structural failure modes. While the Altman Z-score (3.765) is below the 4.5 waiver threshold, the absence of negative FCF or backlog deterioration in the provided slice prevents a fortress erosion argument. The long thesis survives on reported facts of margin expansion and share count contraction. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.88 | 44.65% | 1.45 | 0.5527 | 5.23% | 0.021 | 0.713 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $174.05 was 27% above JCI's recorded price of $137.04 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on JCI surged to 189% of volume, well above its 20-day avg of 10%
- **[medium] `price_sentiment_divergence`:** JCI price down 5.0% with significantly lower volume (0 vs 4.68M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.713)
- [MODIFIED] Our future success depends on our ability to develop or acquire, manufacture and bring competitive, and increasingly complex, products and services to market quickly and cost-effectively. Our ability 
- [MODIFIED] Supply chain disruptions, component shortages and supplier concentration could adversely affect our business, financial condition and results of operations. We use a wide range of materials (primarily
<!-- STAGE5_END -->
