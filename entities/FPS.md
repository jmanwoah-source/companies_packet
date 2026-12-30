---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 32.32
quant_composite_score: 66.16
market_cap: 6506292270.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -40.87
s5_sv_pct: 31.0
s5_dtc: 2.14
s5_pc_vol: 0.596
s5_em_5d_pct: 10.72
s5_div: 0.566
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 926e275b50d4218ba91d3b014024db4b16016c3c89dc44e59567421d59d8e68b
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.32 / 66.16 |
| Market Cap | $6.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.70 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.643 / 0.358 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8097 / 0.8950 / 0.905 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 3131 / 51 |
| 25d Skew Norm / 5d Delta | -0.0100 / -0.0720 |
| 25d Call Wing (Spread / OI) | 48.28% / 2196.0 |
| 25d Put Wing (Spread / OI) | 17.65% / 952.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-15 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.65%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -40.87 | 31.0% | 2.14 | 0.5959 | 10.72% | 0.5664 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.00 was 66% above FPS's recorded price of $22.84 (13 analysts)
- **[medium] `sentisense_score_3std_deviation`:** FPS SentiSense Score is significantly below, 3.5 standard deviations below baseline (current: -22.23, baseline: 5.91)
- **[medium] `price_sentiment_divergence`:** FPS price down 3.8% with significantly lower volume (0 vs 5.99M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
