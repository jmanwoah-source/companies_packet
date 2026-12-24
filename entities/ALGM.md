---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.58
quant_composite_score: 76.29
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
s5_d30: 8.45
s5_sv_pct: 34.52
s5_dtc: 4.86
s5_pc_vol: 0.204
s5_em_5d_pct: 9.9
s5_div: 0.173
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5e04a10f9dc9e3c0ea8004a6617c5045a038d36c085d74c0cbeedaa9b39945af
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.58 / 76.29 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.767 / 0.270 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6671 / 0.8406 / 0.794 |
| Primary 0.45d Spread / OI / DTE | 20.18% / 5159 / 57 |
| 25d Skew Norm / 5d Delta | 0.0477 / -0.0563 |
| 25d Call Wing (Spread / OI) | 28.57% / 61.0 |
| 25d Put Wing (Spread / OI) | 37.04% / 31.0 |
| Risk Note |  | convexity_gate: spread 20.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.45 | 34.52% | 4.86 | 0.2043 | 9.9% | 0.1729 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.00 was 40% above ALGM's recorded price of $33.37 (14 analysts)
- **[medium] `sentisense_score_3std_deviation`:** ALGM SentiSense Score is significantly below, 3.6 standard deviations below baseline (current: -25.35, baseline: 5.16)
- **[medium] `price_sentiment_divergence`:** ALGM price down 4.5% with significantly lower volume (0 vs 2.34M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
