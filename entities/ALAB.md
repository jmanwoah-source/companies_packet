---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 20.87
quant_composite_score: 60.44
market_cap: 36151923359.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 32.86
s5_dtc: 1.5
s5_pc_vol: 0.333
s5_em_5d_pct: 14.98
s5_div: 0.134
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5a77ac1f44cba69dae56cddb739ceee4761afc4a859f4589c926f8cbe53b490f
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.87 / 60.44 |
| Market Cap | $36.15B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.605 / 0.424 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8978 / 1.6046 / 0.559 |
| Primary 0.45d Spread / OI / DTE | 20.91% / 973 / 48 |
| 25d Skew Norm / 5d Delta | 0.2619 / N/A |
| 25d Call Wing (Spread / OI) | 39.49% / 582.0 |
| 25d Put Wing (Spread / OI) | 28.28% / 471.0 |
| Risk Note |  | convexity_gate: spread 20.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.08%), QTUM (0.87%), SMH (0.87%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=58 C=55 fin=78 mc=33085343421 kill=25% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 32.86% | 1.5 | 0.3331 | 14.98% | 0.1341 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 sits 63% above current price $206.84 for ALAB (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio fell to the 1st percentile of its 1-year range (0.33): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALAB price up 8.7% with lower than average volume (3.30M vs 5.36M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
