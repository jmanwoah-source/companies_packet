---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 55.23
quant_composite_score: 77.61
market_cap: 6144614850.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.65
s5_sv_pct: 42.39
s5_dtc: 4.94
s5_pc_vol: 0.066
s5_em_5d_pct: 9.07
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 6d4d84a39fa85865c6c1f2493bd560cc861b4cf545d0d54e5620d1d0ad01e24e
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.23 / 77.61 |
| Market Cap | $6.14B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.795 / 0.267 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7329 / 0.8412 / 0.871 |
| Primary 0.45d Spread / OI / DTE | 13.64% / 5180 / 51 |
| 25d Skew Norm / 5d Delta | -0.0010 / -0.0487 |
| 25d Call Wing (Spread / OI) | 76.19% / 237.0 |
| 25d Put Wing (Spread / OI) | 55.74% / 35.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 36, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.65 | 42.39% | 4.94 | 0.0662 | 9.07% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.00 was 45% above ALGM's recorded price of $32.38 (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price down 3.0% with significantly lower volume (0 vs 2.01M average, 0.0x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** ALGM shows unusual volume drop: 441.42K vs 2.09M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
