---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.76
quant_composite_score: 25.12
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
s5_d30: 5.24
s5_sv_pct: 42.55
s5_dtc: 5.55
s5_pc_vol: 0.561
s5_em_5d_pct: 8.73
s5_div: 0.917
s5_wc_mat: 0.027
s5_updated: "2026-12-29"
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
wiki_state_hash: 86992a9344f05c9e6592957d89d885244ed816a1562cb23c80ba440d326bd104
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.76 / 25.12 |
| Market Cap | $6.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 202.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.179 / 0.644 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7069 / 0.5810 / 1.217 |
| Primary 0.45d Spread / OI / DTE | 22.06% / 14 / 52 |
| 25d Skew Norm / 5d Delta | 0.0680 / 0.0286 |
| 25d Call Wing (Spread / OI) | 57.14% / 71.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.1%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.24 | 42.55% | 5.55 | 0.5613 | 8.73% | 0.9166 | 0.027 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 99th percentile of its 1-year range (12.24): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (1.00) while the share price fell 2.1% on Dec 24
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio reached the 99th percentile of its 1-year range (12.24): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
