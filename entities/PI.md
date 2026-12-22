---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -59.76
quant_composite_score: 20.12
market_cap: 6628946595.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.44
s5_sv_pct: 47.71
s5_dtc: 6.9
s5_pc_vol: 0.081
s5_em_5d_pct: 8.66
s5_div: 0.116
s5_wc_mat: 0.027
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: d38bcde19c7c9a4d66d4c1b6a916ada51d9c1c3ffd6963b04b56a1b27d5253b0
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.76 / 20.12 |
| Market Cap | $6.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 214.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.238 / 0.824 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7069 / 0.6604 / 1.071 |
| Primary 0.45d Spread / OI / DTE | 17.69% / 13 / 59 |
| 25d Skew Norm / 5d Delta | 0.1034 / 0.0492 |
| 25d Call Wing (Spread / OI) | 48.10% / 0.0 |
| 25d Put Wing (Spread / OI) | 39.23% / 0.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.44 | 47.71% | 6.9 | 0.0808 | 8.66% | 0.1164 | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bearish (-0.33) while the share price rose 7.1% on Dec 17
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio fell to the 4th percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PI price up 7.1% with significantly lower volume (0 vs 438.00K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
