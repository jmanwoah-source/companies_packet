---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 15.87
quant_composite_score: 57.93
market_cap: 17380864659.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.44
s5_sv_pct: 31.31
s5_dtc: 1.19
s5_pc_vol: 2.125
s5_em_5d_pct: 10.79
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/retail_crowded
wiki_state_hash: ba62cf36050659b3d67dd0d75038edf5acf061a675c1f3b590a9b4a90d561874
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.87 / 57.93 |
| Market Cap | $17.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 226.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.591 / 0.455 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7415 / 1.1739 / 0.632 |
| Primary 0.45d Spread / OI / DTE | 18.80% / 3 / 37 |
| 25d Skew Norm / 5d Delta | 0.1813 / N/A |
| 25d Call Wing (Spread / OI) | 33.77% / 21.0 |
| 25d Put Wing (Spread / OI) | 30.19% / 9.0 |
| Risk Note |  | convexity_gate: OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.45%)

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 31.31% | 1.19 | 2.125 | 10.79% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 was 46% above MTSI's recorded price of $220.12 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MTSI surged to 112% of volume, well above its 20-day avg of 12%
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bearish (-0.33) while the share price rose 2.3% on Dec 8
<!-- STAGE5_END -->
