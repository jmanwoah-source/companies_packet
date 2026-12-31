---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -42.2
quant_composite_score: 28.9
market_cap: 6247213578.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.09
s5_sv_pct: 55.78
s5_dtc: 5.55
s5_pc_vol: 0.636
s5_em_5d_pct: 8.94
s5_div: 0.311
s5_wc_mat: 0.027
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 1118c7aa166362cef911cb93c930d686d7b752b859d0aca30c3d86617c6372ff
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -42.20 / 28.90 |
| Market Cap | $6.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 202.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.223 / 0.605 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7687 / 0.5824 / 1.320 |
| Primary 0.45d Spread / OI / DTE | 24.75% / 14 / 50 |
| 25d Skew Norm / 5d Delta | 0.0855 / N/A |
| 25d Call Wing (Spread / OI) | 43.36% / 2.0 |
| 25d Put Wing (Spread / OI) | 34.95% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.7%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.09 | 55.78% | 5.55 | 0.6364 | 8.94% | 0.3111 | 0.027 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (0.50) while the share price fell 1.5% on Dec 30
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 100th percentile of its 1-year range (18.79): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (1.00) while the share price fell 2.1% on Dec 24
<!-- STAGE5_END -->
