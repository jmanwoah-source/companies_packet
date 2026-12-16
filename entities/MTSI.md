---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 33.65
quant_composite_score: 66.83
market_cap: 17544422166.0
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
s5_sv_pct: 53.16
s5_dtc: 1.71
s5_pc_vol: 0.091
s5_em_5d_pct: 10.58
s5_div: 0.084
s5_wc_mat: 0.714
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: b50f515cf7e938b4724a9858d8cb9c4fcd0fa07cfccab92e0d45092705689c76
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.65 / 66.83 |
| Market Cap | $17.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 228.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.701 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7483 / 1.1222 / 0.667 |
| Primary 0.45d Spread / OI / DTE | 20.73% / 15 / 30 |
| 25d Skew Norm / 5d Delta | 0.0470 / -0.0510 |
| 25d Call Wing (Spread / OI) | 30.87% / 0.0 |
| 25d Put Wing (Spread / OI) | 39.13% / 4.0 |
| Risk Note |  | convexity_gate: spread 20.7%; OI 15 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.43%)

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 53.16% | 1.71 | 0.0908 | 10.58% | 0.084 | 0.714 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.35 was 37% above MTSI's recorded price of $231.37 (17 analysts)
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bearish (-1.00) while the share price rose 4.2% on Dec 9
- **[medium] `price_sentiment_divergence`:** MTSI price down 5.2% with significantly lower volume (0 vs 1.55M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
