---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -62.4
quant_composite_score: 18.8
market_cap: 6628946595.0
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
wiki_state_hash: a2e4266e6bfe7481ff60e308185ecff26de374338eb62c76d33955329ac28db6
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.40 / 18.80 |
| Market Cap | $6.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 214.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.305 / 0.927 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6792 / 0.7758 / 0.875 |
| Primary 0.45d Spread / OI / DTE | 16.02% / 11 / 60 |
| 25d Skew Norm / 5d Delta | 0.0873 / 0.0286 |
| 25d Call Wing (Spread / OI) | 49.32% / 0.0 |
| 25d Put Wing (Spread / OI) | 41.55% / 0.0 |
| Risk Note |  | convexity_gate: OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 45, tag: CLEAN_WINDOW)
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
