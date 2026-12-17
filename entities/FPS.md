---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -19.48
quant_composite_score: 40.26
market_cap: 5806248165.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.24
s5_sv_pct: 35.26
s5_dtc: 2.01
s5_pc_vol: 1.781
s5_em_5d_pct: 11.82
s5_div: -0.251
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
wiki_state_hash: 8fdb9774ee0a7f2869fa4ad25b37c525831762508e5faf2ec25cce8e3b33790d
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.48 / 40.26 |
| Market Cap | $5.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.457 / 0.625 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8216 / 1.1293 / 0.728 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1345 / 0.0140 |
| 25d Call Wing (Spread / OI) | 51.43% / 0.0 |
| 25d Put Wing (Spread / OI) | 43.48% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-15 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.24 | 35.26% | 2.01 | 1.7809 | 11.82% | -0.2511 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.00 was 71% above FPS's recorded price of $22.10 (13 analysts)
- **[medium] `price_sentiment_divergence`:** FPS price up 5.6% with significantly lower volume (0 vs 6.91M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FPS price down 6.7% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
