---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 64.38
quant_composite_score: 82.19
market_cap: 50302200150.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.66
s5_sv_pct: 41.3
s5_dtc: 3.01
s5_pc_vol: 2.514
s5_em_5d_pct: 3.92
s5_div: -0.186
s5_wc_mat: 0.981
s5_updated: "2026-12-11"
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
wiki_state_hash: 3adb77625db56caa7b0da466610748e8ec5695855fc226bf84afae53252e43b3
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.38 / 82.19 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 270.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.850 / 0.200 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2689 / 0.2492 / 1.079 |
| Primary 0.45d Spread / OI / DTE | 54.55% / 238 / 35 |
| 25d Skew Norm / 5d Delta | 0.0911 / 0.0454 |
| 25d Call Wing (Spread / OI) | 42.11% / 526.0 |
| 25d Put Wing (Spread / OI) | 76.69% / 210.0 |
| Risk Note |  | convexity_gate: spread 54.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.26%), JEDI (1.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.66 | 41.3% | 3.01 | 2.5135 | 3.92% | -0.1856 | 0.981 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 100th percentile of its 1-year range (2.51): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LHX surged to 60% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.68) while the share price fell 0.4% on Dec 9

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
