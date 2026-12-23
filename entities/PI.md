---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.99
quant_composite_score: 25.0
market_cap: 6628946595.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.08
s5_sv_pct: 52.37
s5_dtc: 6.9
s5_pc_vol: 12.271
s5_em_5d_pct: 7.84
s5_div: 0.099
s5_wc_mat: 0.027
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: a5a697a51d6b7fbdfbed1c7d25c9c511e1a6180dff9f4204fad20e3e85437186
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.99 / 25.00 |
| Market Cap | $6.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 214.81 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.178 / 0.645 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7040 / 0.6077 / 1.158 |
| Primary 0.45d Spread / OI / DTE | 18.68% / 13 / 58 |
| 25d Skew Norm / 5d Delta | 0.0575 / 0.0321 |
| 25d Call Wing (Spread / OI) | 53.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 41.44% / 0.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.08 | 52.37% | 6.9 | 12.2708 | 7.84% | 0.0988 | 0.027 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 99th percentile of its 1-year range (12.27): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PI price down 2.4% with lower than average volume (266.30K vs 437.98K average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bearish (-0.33) while the share price rose 7.1% on Dec 17
<!-- STAGE5_END -->
