---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 44.4
quant_composite_score: 72.2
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
s5_d30: 2.12
s5_sv_pct: 77.07
s5_dtc: 4.86
s5_pc_vol: 0.48
s5_em_5d_pct: 10.31
s5_div: -0.084
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 4eacc675f72efd1eb8ebed0d6be4d1cf8c97317dc41006549a882cccc8544a7a
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.40 / 72.20 |
| Market Cap | $5.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 29.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.745 / 0.339 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7078 / 0.9430 / 0.751 |
| Primary 0.45d Spread / OI / DTE | 20.29% / 886 / 30 |
| 25d Skew Norm / 5d Delta | 0.0332 / -0.1214 |
| 25d Call Wing (Spread / OI) | 48.65% / 349.0 |
| 25d Put Wing (Spread / OI) | 51.16% / 126.0 |
| Risk Note |  | convexity_gate: spread 20.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.12 | 77.07% | 4.86 | 0.4803 | 10.31% | -0.084 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.14 was 69% above ALGM's recorded price of $27.83 (14 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 34% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** ALGM price down 5.3% with lower than average volume (1.31M vs 2.40M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
