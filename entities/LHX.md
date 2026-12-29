---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 42.06
quant_composite_score: 71.03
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
s5_d30: 49.12
s5_sv_pct: 41.95
s5_dtc: 4.15
s5_pc_vol: 1.439
s5_em_5d_pct: 3.71
s5_div: -0.168
s5_wc_mat: 0.981
s5_updated: "2026-12-29"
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
wiki_state_hash: d1c18ed0afd5a68d63df1cdc92b7ebe1bd25e6074dad534167e1ffd56956ef42
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.06 / 71.03 |
| Market Cap | $51.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 274.75 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.570 / 0.189 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2926 / 0.2061 / 1.420 |
| Primary 0.45d Spread / OI / DTE | 35.90% / 652 / 52 |
| 25d Skew Norm / 5d Delta | 0.0728 / 0.0326 |
| 25d Call Wing (Spread / OI) | 44.27% / 4467.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 99.0 |
| Risk Note |  | convexity_gate: spread 35.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 30, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (4.17%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 49.12 | 41.95% | 4.15 | 1.4393 | 3.71% | -0.1679 | 0.981 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LHX put/call volume ratio reached the 95th percentile of its 1-year range (1.44): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** LHX shows unusual volume drop: 576.31K vs 1.19M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LHX price up 3.1% with significantly lower volume (0 vs 1.17M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
