---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 49.94
quant_composite_score: 74.97
market_cap: 49158926010.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.21
s5_sv_pct: 55.4
s5_dtc: 3.01
s5_pc_vol: 0.588
s5_em_5d_pct: 3.3
s5_div: -0.241
s5_wc_mat: 0.981
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7d0ca9ea9a3c702ef0b7049abb4917bb26d21ee50ee6fd7b52f1fd578a1a2fb9
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.94 / 74.97 |
| Market Cap | $49.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 264.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.592 / 0.126 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2803 / 0.2163 / 1.296 |
| Primary 0.45d Spread / OI / DTE | 26.87% / 650 / 58 |
| 25d Skew Norm / 5d Delta | 0.0082 / -0.1274 |
| 25d Call Wing (Spread / OI) | 29.41% / 4465.0 |
| 25d Put Wing (Spread / OI) | 17.48% / 98.0 |
| Risk Note |  | convexity_gate: spread 26.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.17%), JEDI (1.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.21 | 55.4% | 3.01 | 0.5876 | 3.3% | -0.2415 | 0.981 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** LHX price up 3.1% with significantly lower volume (0 vs 1.17M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $324.48 was 25% above LHX's recorded price of $257.97 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 3rd percentile of its 1-year range (0.12): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
