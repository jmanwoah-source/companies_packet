---
ticker: JCI
name: "Johnson Controls International plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -34.12
quant_composite_score: 32.94
market_cap: 85462478000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.04
s5_sv_pct: 46.32
s5_dtc: 2.45
s5_pc_vol: 0.092
s5_em_5d_pct: 4.68
s5_div: -0.099
s5_wc_mat: 0.713
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e281936979f898acdaf47e70425bd4de3f3b310bf85e7e1eb332c232c9f56565
---

# Johnson Controls International plc (JCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.12 / 32.94 |
| Market Cap | $85.46B (Sweet Spot $2B-$80B: No) |
| Price | 142.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.427 / 0.730 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3546 / 0.4353 / 0.815 |
| Primary 0.45d Spread / OI / DTE | 17.39% / 2 / 60 |
| 25d Skew Norm / 5d Delta | 0.1145 / 0.0020 |
| 25d Call Wing (Spread / OI) | 37.21% / 5.0 |
| 25d Put Wing (Spread / OI) | 20.29% / 0.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (8.83%)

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.04 | 46.32% | 2.45 | 0.0916 | 4.68% | -0.0992 | 0.713 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in JCI rose 25% to 10.66M shares (1.8% of float, ~2.5 days to cover)
- **[medium] `options_skew_extreme`:** JCI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** JCI price up 2.7% with significantly lower volume (0 vs 4.46M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.713)
- [MODIFIED] Our future success depends on our ability to develop or acquire, manufacture and bring competitive, and increasingly complex, products and services to market quickly and cost-effectively. Our ability 
- [MODIFIED] Supply chain disruptions, component shortages and supplier concentration could adversely affect our business, financial condition and results of operations. We use a wide range of materials (primarily
<!-- STAGE5_END -->
