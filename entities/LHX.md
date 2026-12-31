---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 53.66
quant_composite_score: 76.83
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
s5_d30: 40.34
s5_sv_pct: 44.1
s5_dtc: 4.15
s5_pc_vol: 0.943
s5_em_5d_pct: 3.85
s5_div: -0.12
s5_wc_mat: 0.981
s5_updated: "2026-12-31"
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
wiki_state_hash: d20dd28269e4b791160ea57272f613816b49fb44d20cac37f3f3c5810e678fc5
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.66 / 76.83 |
| Market Cap | $51.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 274.75 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.651 / 0.141 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2879 / 0.2069 / 1.392 |
| Primary 0.45d Spread / OI / DTE | 26.19% / 652 / 50 |
| 25d Skew Norm / 5d Delta | 0.0316 / N/A |
| 25d Call Wing (Spread / OI) | 38.02% / 4468.0 |
| 25d Put Wing (Spread / OI) | 70.37% / 100.0 |
| Risk Note |  | convexity_gate: spread 26.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (4.17%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 40.34 | 44.1% | 4.15 | 0.943 | 3.85% | -0.1205 | 0.981 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 95th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** LHX shows unusual volume drop: 576.31K vs 1.19M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LHX price up 3.1% with significantly lower volume (0 vs 1.17M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
