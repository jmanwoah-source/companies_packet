---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.6
quant_composite_score: 76.3
market_cap: 6144614850.0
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
s5_sv_pct: 45.17
s5_dtc: 4.94
s5_pc_vol: 1.333
s5_em_5d_pct: 8.87
s5_div: 0.075
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: bd5e19fb62fe57c56b89b65178443ac0b6b7c3cd4c96f01de1c67f9707f687b0
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.60 / 76.30 |
| Market Cap | $6.14B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.95 |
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

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.79%)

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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 45.17% | 4.94 | 1.3333 | 8.87% | 0.0747 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.00 was 42% above ALGM's recorded price of $32.95 (14 analysts)
- **[high] `volume_drop_anomaly`:** ALGM shows unusual volume drop: 441.42K vs 2.09M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `sentisense_score_3std_deviation`:** ALGM SentiSense Score is significantly below, 3.6 standard deviations below baseline (current: -25.35, baseline: 5.16)
<!-- STAGE5_END -->
