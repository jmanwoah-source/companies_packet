---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 22.27
quant_composite_score: 61.14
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
s5_d30: -12.29
s5_sv_pct: 48.08
s5_dtc: 1.71
s5_pc_vol: 0.25
s5_em_5d_pct: 10.65
s5_div: 0.092
s5_wc_mat: 0.714
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: a9237973195bf18b136d2ba08545136691e18c9899aa9533abe43d89e7c2e8b2
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.27 / 61.14 |
| Market Cap | $17.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 228.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.596 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7837 / 1.1384 / 0.688 |
| Primary 0.45d Spread / OI / DTE | 19.86% / 5 / 31 |
| 25d Skew Norm / 5d Delta | 0.0126 / -0.0660 |
| 25d Call Wing (Spread / OI) | 53.97% / 94.0 |
| 25d Put Wing (Spread / OI) | 36.73% / 10.0 |
| Risk Note |  | convexity_gate: spread 19.9%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.29 | 48.08% | 1.71 | 0.25 | 10.65% | 0.0923 | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]], [[MXL]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.35 was 37% above MTSI's recorded price of $231.40 (17 analysts)
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bearish (-1.00) while the share price rose 4.2% on Dec 9
- **[medium] `price_sentiment_divergence`:** MTSI price down 5.2% with significantly lower volume (0 vs 1.55M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
