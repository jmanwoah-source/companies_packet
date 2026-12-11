---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.41
quant_composite_score: 11.8
market_cap: 5685569203.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 68.49
s5_dtc: 6.9
s5_pc_vol: 0.391
s5_em_5d_pct: 9.01
s5_div: 0.058
s5_wc_mat: 0.027
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ecca8ddcf5377e82fba4c0ff7157f612bd9ae055243e4aba36afb1e78307a1b1
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.41 / 11.80 |
| Market Cap | $5.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 184.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.163 / 1.018 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6280 / 0.7839 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 42 / 35 |
| 25d Skew Norm / 5d Delta | 0.0904 / N/A |
| 25d Call Wing (Spread / OI) | 79.65% / 33.0 |
| 25d Put Wing (Spread / OI) | 74.19% / 10.0 |
| Risk Note |  | convexity_gate: spread 35.3%; OI 42 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 68.49% | 6.9 | 0.3913 | 9.01% | 0.0583 | 0.027 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PI surged to 128% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** PI sentiment reads bullish (1.00) while the share price fell 2.6% on Dec 9
- **[high] `options_pc_ratio_extreme`:** PI put/call volume ratio fell to the 1st percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
