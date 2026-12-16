---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 42.14
quant_composite_score: 71.07
market_cap: 49508983890.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.7
s5_sv_pct: 51.98
s5_dtc: 3.01
s5_pc_vol: 0.32
s5_em_5d_pct: 3.65
s5_div: -0.374
s5_wc_mat: 0.981
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 884cb920cb1528f37aac3c9dffc1803c399dc83c7f3a014128b3d1da0afc7186
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.14 / 71.07 |
| Market Cap | $49.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 265.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.574 / 0.192 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2829 / 0.2033 / 1.392 |
| Primary 0.45d Spread / OI / DTE | 24.82% / 234 / 30 |
| 25d Skew Norm / 5d Delta | 0.1870 / 0.0959 |
| 25d Call Wing (Spread / OI) | 64.29% / 235.0 |
| 25d Put Wing (Spread / OI) | 71.56% / 361.0 |
| Risk Note |  | convexity_gate: spread 24.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (4.15%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.7 | 51.98% | 3.01 | 0.3196 | 3.65% | -0.3741 | 0.981 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LHX sentiment reads bullish (0.95) while the share price fell 1.5% on Dec 15
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 97th percentile of its 1-year range (1.77): put activity is unusually heavy relative to this stock's own history.
- **[high] `options_pc_ratio_extreme`:** LHX put/call volume ratio fell to the 1st percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
