---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 63.67
quant_composite_score: 81.84
market_cap: 5717568780.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.1
s5_sv_pct: 43.66
s5_dtc: 3.66
s5_pc_vol: 0.015
s5_em_5d_pct: 9.69
s5_div: 0.273
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 72d3a8dd511e47dc1d92345c68568f16b71ad29184186371145d0a3d9a468b4c
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 63.67 / 81.84 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.66 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.867 / 0.228 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.1 | 43.66% | 3.66 | 0.0145 | 9.69% | 0.2728 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 was 41% above ALGM's $33.57 price on Dec 4 (14 analysts)
- **[medium] `volume_spike_anomaly`:** ALGM shows unusual volume spike: 5.39M vs 2.42M average (2.2x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** ALGM sentiment reads bearish (-1.00) while the share price rose 2.5% on Nov 30
<!-- STAGE5_END -->
