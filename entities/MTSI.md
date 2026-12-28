---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 34.66
quant_composite_score: 67.33
market_cap: 18844435590.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 45.07
s5_dtc: 2.29
s5_pc_vol: 0.8
s5_em_5d_pct: 8.66
s5_div: null
s5_wc_mat: 0.714
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
wiki_state_hash: 05b5b63c632826b8813f2633fbe315fbc69063d3661f67e9edd26ce5e0a1c0bc
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 34.66 / 67.33 |
| Market Cap | $18.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 245.41 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.634 / 0.327 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6998 / 0.7591 / 0.922 |
| Primary 0.45d Spread / OI / DTE | 13.85% / 34 / 53 |
| 25d Skew Norm / 5d Delta | 0.0765 / 0.0201 |
| 25d Call Wing (Spread / OI) | 53.33% / 812.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 25.0 |
| Risk Note |  | convexity_gate: OI 34 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.74%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 0% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=73 B=58 C=95 fin=78 mc=16112732482 kill=0% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 45.07% | 2.29 | 0.8 | 8.66% | None | 0.714 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bullish (0.80) while the share price fell 2.0% on Dec 24
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.35 was 29% above MTSI's recorded price of $245.41 (17 analysts)
- **[high] `volume_drop_anomaly`:** MTSI shows unusual volume drop: 387.82K vs 1.30M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
