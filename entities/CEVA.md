---
ticker: CEVA
name: "CEVA, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -79.91
quant_composite_score: 10.05
market_cap: 785926399.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.09
s5_sv_pct: 36.6
s5_dtc: 4.82
s5_pc_vol: 9.8
s5_em_5d_pct: 10.79
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 927905bf54f05e9917d5e270ffc8c0e8a26a9222d66529ff16b697567aa76467
---

# CEVA, Inc. (CEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.91 / 10.05 |
| Market Cap | $785.9M (Sweet Spot $2B-$80B: No) |
| Price | 27.55 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.080 / 1.012 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 128.57% / 9.0 |
| 25d Put Wing (Spread / OI) | 68.85% / 0.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ARM]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.09 | 36.6% | 4.82 | 9.8 | 10.79% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ARM]], [[RMBS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $37.11 was 40% above CEVA's recorded price of $26.43 (9 analysts)
- **[medium] `price_sentiment_divergence`:** CEVA price up 3.7% with significantly lower volume (0 vs 383.65K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** CEVA price down 6.0% with significantly lower volume (0 vs 374.45K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
