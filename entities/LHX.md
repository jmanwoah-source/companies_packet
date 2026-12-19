---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 33.48
quant_composite_score: 66.74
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
s5_d30: -7.84
s5_sv_pct: 45.22
s5_dtc: 3.01
s5_pc_vol: 0.119
s5_em_5d_pct: 3.78
s5_div: -0.418
s5_wc_mat: 0.981
s5_updated: "2026-12-18"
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
wiki_state_hash: 458522f8d3fd25f3497cb1ae079a120f9ca916ef308597fc24fbcfc88d62cb41
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.48 / 66.74 |
| Market Cap | $49.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 264.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.472 / 0.176 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2633 / 0.2105 / 1.251 |
| Primary 0.45d Spread / OI / DTE | 35.46% / 0 / 42 |
| 25d Skew Norm / 5d Delta | 0.1356 / 0.0927 |
| 25d Call Wing (Spread / OI) | 93.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 53.33% / 1.0 |
| Risk Note |  | convexity_gate: spread 35.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.17%), JEDI (1.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.84 | 45.22% | 3.01 | 0.1193 | 3.78% | -0.418 | 0.981 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $324.48 was 25% above LHX's recorded price of $257.97 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 3rd percentile of its 1-year range (0.12): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.27) while the share price fell 2.2% on Dec 16

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
