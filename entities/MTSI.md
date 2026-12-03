---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 48.72
quant_composite_score: 74.36
market_cap: 16090833617.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.07
s5_sv_pct: 31.15
s5_dtc: 1.19
s5_pc_vol: 1.406
s5_em_5d_pct: 11.27
s5_div: 0.058
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/retail_crowded
- signal/sympathy_lag
wiki_state_hash: e63693748fb16e8da2ef7ba7f6b251760ea99c0e803ec8e08c12f31aef1fda25
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 48.72 / 74.36 |
| Market Cap | $16.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 209.55 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.694 / 0.241 |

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
- Constituent ETFs: XSD (2.30%)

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.07 | 31.15% | 1.19 | 1.4063 | 11.27% | 0.0583 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMTC]], [[SWKS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 sat 37% above MTSI's price of $234.42 when this signal was computed (16 analysts)
- **[medium] `price_sentiment_divergence`:** MTSI price up 6.8% with lower than average volume (1.19M vs 1.53M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MTSI price up 4.8% with lower than average volume (851.86K vs 1.70M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
