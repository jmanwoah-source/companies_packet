---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 2.12
quant_composite_score: 51.06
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
s5_d30: -26.25
s5_sv_pct: 36.98
s5_dtc: 2.01
s5_pc_vol: 0.503
s5_em_5d_pct: 11.62
s5_div: 0.023
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b949569bb50001a0ef969359e10e4d6ece98b1e66d118ee1f782b02b6e75dc93
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.12 / 51.06 |
| Market Cap | $5.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.595 / 0.577 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8472 / 1.1466 / 0.739 |
| Primary 0.45d Spread / OI / DTE | 34.48% / 518 / 31 |
| 25d Skew Norm / 5d Delta | 0.0619 / 0.0337 |
| 25d Call Wing (Spread / OI) | 30.30% / 3373.0 |
| 25d Put Wing (Spread / OI) | 26.67% / 396.0 |
| Risk Note |  | convexity_gate: spread 34.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.25 | 36.98% | 2.01 | 0.5034 | 11.62% | 0.0232 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.77 was 82% above FPS's recorded price of $21.22 (13 analysts)
- **[medium] `price_sentiment_divergence`:** FPS price down 6.7% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** FPS sentiment reads bullish (0.50) while the share price fell 6.7% on Dec 9
<!-- STAGE5_END -->
