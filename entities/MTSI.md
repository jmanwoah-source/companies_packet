---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.96
quant_composite_score: 69.98
market_cap: 20871627227.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.08
s5_sv_pct: 49.69
s5_dtc: 1.71
s5_pc_vol: 0.33
s5_em_5d_pct: 9.21
s5_div: 0.037
s5_wc_mat: 0.714
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: ce2b667766d456bc493abe67e7d0298c71304e291f0c25dfecfb992f76c415ec
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.96 / 69.98 |
| Market Cap | $20.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 271.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.701 / 0.341 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6827 / 0.9287 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 14.61% / 50 / 58 |
| 25d Skew Norm / 5d Delta | 0.0564 / 0.0120 |
| 25d Call Wing (Spread / OI) | 36.87% / 807.0 |
| 25d Put Wing (Spread / OI) | 24.24% / 24.0 |
| Risk Note |  | convexity_gate: OI 50 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.64%)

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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.08 | 49.69% | 1.71 | 0.3302 | 9.21% | 0.0373 | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MXL]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** MTSI price down 3.7% with significantly lower volume (0 vs 1.41M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** MTSI rose 24.7% over the 5 sessions to Dec 17. Quinn Bolton at Needham raised its price target to $300 on Nov 5, 35 days before the move began. Of the 4 firms that published a price target on MTSI in the 90 days before the move, 1 had revised upward, 2 had revised downward and 1 left targets unchanged.
- **[high] `mentions_3std_deviation`:** MTSI Mentions is significantly above, 4.1 standard deviations above baseline (current: 12.00, baseline: 3.52)

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
