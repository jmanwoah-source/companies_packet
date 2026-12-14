---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 33.26
quant_composite_score: 66.63
market_cap: 5562787890.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 47.7
s5_dtc: 4.86
s5_pc_vol: 0.41
s5_em_5d_pct: 10.17
s5_div: -0.136
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: f1b99560f8ab166386aa984f8c57a69d084afe6265ea82c1d319d633c900a682
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.26 / 66.63 |
| Market Cap | $5.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 29.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.633 / 0.339 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7186 / 0.9711 / 0.740 |
| Primary 0.45d Spread / OI / DTE | 37.68% / 659 / 32 |
| 25d Skew Norm / 5d Delta | 0.0099 / -0.0879 |
| 25d Call Wing (Spread / OI) | 80.00% / 882.0 |
| 25d Put Wing (Spread / OI) | 76.92% / 125.0 |
| Risk Note |  | convexity_gate: spread 37.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.59%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=52 C=85 fin=67 mc=5253226110 kill=5% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 47.7% | 4.86 | 0.4105 | 10.17% | -0.1359 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 59% above ALGM's recorded price of $29.83 (14 analysts)
- **[medium] `sentiment_price_divergence`:** ALGM sentiment reads bullish (0.33) while the share price fell 3.3% on Dec 10
- **[medium] `price_sentiment_divergence`:** ALGM price down 3.3% with lower than average volume (2.01M vs 2.54M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
