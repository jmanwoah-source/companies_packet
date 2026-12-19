---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 42.67
quant_composite_score: 71.33
market_cap: 6396366900.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 40.44
s5_dtc: 4.86
s5_pc_vol: 0.077
s5_em_5d_pct: 9.42
s5_div: 0.027
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a39350b7cf4d287f7980b782258b5341e4c3ead0b685ab03610c12d5672d29e2
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.67 / 71.33 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.661 / 0.274 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6567 / 1.0876 / 0.604 |
| Primary 0.45d Spread / OI / DTE | 20.22% / 386 / 28 |
| 25d Skew Norm / 5d Delta | 0.1040 / N/A |
| 25d Call Wing (Spread / OI) | 48.28% / 992.0 |
| 25d Put Wing (Spread / OI) | 88.89% / 156.0 |
| Risk Note |  | convexity_gate: spread 20.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.69%)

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 40.44% | 4.86 | 0.0772 | 9.42% | 0.027 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.14 was 36% above ALGM's recorded price of $34.59 (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price up 13.3% with significantly lower volume (0 vs 2.46M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ALGM price up 9.7% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
