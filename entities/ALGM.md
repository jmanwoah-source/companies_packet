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
s5_sv_pct: 52.03
s5_dtc: 4.86
s5_pc_vol: 0.17
s5_em_5d_pct: 9.83
s5_div: -0.097
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 9dc87ec535b87e082c7ecefb8a814bf12cba6da507d15340d723efd2940bdf2a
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
| IV 45d / RV 20d / Vol Ratio | 0.7220 / 0.9741 / 0.741 |
| Primary 0.45d Spread / OI / DTE | 29.51% / 662 / 31 |
| 25d Skew Norm / 5d Delta | -0.0148 / -0.0214 |
| 25d Call Wing (Spread / OI) | 35.29% / 882.0 |
| 25d Put Wing (Spread / OI) | 60.00% / 130.0 |
| Risk Note |  | convexity_gate: spread 29.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 52.03% | 4.86 | 0.17 | 9.83% | -0.097 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.14 was 66% above ALGM's recorded price of $28.26 (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price down 5.3% with lower than average volume (1.31M vs 2.40M average, 0.5x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ALGM sentiment reads bullish (0.33) while the share price fell 3.3% on Dec 10
<!-- STAGE5_END -->
