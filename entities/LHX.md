---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 48.34
quant_composite_score: 74.17
market_cap: 51158724750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 40.52
s5_sv_pct: 31.32
s5_dtc: 4.15
s5_pc_vol: 0.61
s5_em_5d_pct: 4.06
s5_div: -0.166
s5_wc_mat: 0.981
s5_updated: "2026-12-30"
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
wiki_state_hash: e162bf690c04295b26da5eb657e5907b6636acf1260e3a3f81aa94355a98ce1f
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.34 / 74.17 |
| Market Cap | $51.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 274.75 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.595 / 0.147 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2790 / 0.2057 / 1.356 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 652 / 51 |
| 25d Skew Norm / 5d Delta | 0.0394 / -0.0008 |
| 25d Call Wing (Spread / OI) | 36.62% / 4468.0 |
| 25d Put Wing (Spread / OI) | 89.01% / 99.0 |
| Risk Note |  | convexity_gate: spread 40.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 29, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (4.17%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 40.52 | 31.32% | 4.15 | 0.6098 | 4.06% | -0.1663 | 0.981 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 95th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** LHX shows unusual volume drop: 576.31K vs 1.19M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LHX price up 3.1% with significantly lower volume (0 vs 1.17M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
