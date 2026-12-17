---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 23.33
quant_composite_score: 61.66
market_cap: 5562787890.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 51.32
s5_dtc: 4.86
s5_pc_vol: 0.836
s5_em_5d_pct: 9.9
s5_div: -0.037
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d8cc7dbdd761a39309ba630d8f5ebb167f36e10c463445cac8841d05088ffcbf
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 23.33 / 61.66 |
| Market Cap | $5.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 29.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.559 / 0.357 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6454 / 0.9998 / 0.646 |
| Primary 0.45d Spread / OI / DTE | 23.16% / 388 / 29 |
| 25d Skew Norm / 5d Delta | 0.1446 / -0.0100 |
| 25d Call Wing (Spread / OI) | 22.22% / 1002.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 154.0 |
| Risk Note |  | convexity_gate: spread 23.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 51.32% | 4.86 | 0.8363 | 9.9% | -0.0368 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.14 was 54% above ALGM's recorded price of $30.54 (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price up 9.7% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALGM surged to 34% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
