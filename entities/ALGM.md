---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.31
quant_composite_score: 84.66
market_cap: 5717568780.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 38.18
s5_dtc: 3.66
s5_pc_vol: 0.142
s5_em_5d_pct: 10.31
s5_div: 0.406
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 3b276309fb1c5456afe56b5014b19d53b9083b2a34dd2771fb70c7a7eaffafe3
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.31 / 84.66 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.041 / 0.315 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7365 / 1.0138 / 0.727 |
| Primary 0.45d Spread / OI / DTE | 40.82% / 660 / 39 |
| 25d Skew Norm / 5d Delta | 0.0918 / 0.0234 |
| 25d Call Wing (Spread / OI) | 62.86% / 340.0 |
| 25d Put Wing (Spread / OI) | 32.56% / 121.0 |
| Risk Note |  | convexity_gate: spread 40.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.65%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 38.18% | 3.66 | 0.1418 | 10.31% | 0.4059 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 55% above ALGM's recorded price of $30.66 (14 analysts)
- **[medium] `volume_spike_anomaly`:** ALGM shows unusual volume spike: 5.39M vs 2.42M average (2.2x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** ALGM sentiment reads bearish (-1.00) while the share price rose 2.5% on Nov 30
<!-- STAGE5_END -->
