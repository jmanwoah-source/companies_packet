---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 24.76
quant_composite_score: 62.38
market_cap: 20871627227.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 30.73
s5_dtc: 1.71
s5_pc_vol: 1.023
s5_em_5d_pct: 8.8
s5_div: 0.033
s5_wc_mat: 0.714
s5_updated: "2026-12-24"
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
wiki_state_hash: 1e584e201c92b8ec238d0a91a9b7351211ff20f00a686b0fb0ee03ceab108c8b
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.76 / 62.38 |
| Market Cap | $20.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 271.81 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.634 / 0.419 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6706 / 0.7520 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 13.08% / 34 / 57 |
| 25d Skew Norm / 5d Delta | 0.0680 / 0.0236 |
| 25d Call Wing (Spread / OI) | 29.68% / 806.0 |
| 25d Put Wing (Spread / OI) | 18.18% / 25.0 |
| Risk Note |  | convexity_gate: OI 34 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 30.73% | 1.71 | 1.0233 | 8.8% | 0.0333 | 0.714 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $318.35 was 27% above MTSI's recorded price of $250.41 (17 analysts)
- **[medium] `price_sentiment_divergence`:** MTSI price down 2.1% with lower than average volume (1.10M vs 1.39M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MTSI price down 3.7% with significantly lower volume (0 vs 1.41M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-12, mat=0.714)
- [MODIFIED] The semiconductor industry is highly cyclical and characterized by constant and rapid technological change, price erosion, product obsolescence, evolving standards, short product lifecycles and signif
- [MODIFIED] In the fiscal year ended October 2, 2026, no direct customers individually accounted for 10% or more of our revenue and sales to our top 10 direct and distribution customers accounted for an aggregate
<!-- STAGE5_END -->
