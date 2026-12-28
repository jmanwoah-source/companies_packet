---
ticker: LHX
name: "L3Harris Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 51.13
quant_composite_score: 75.57
market_cap: 51158724750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 33.24
s5_dtc: 4.15
s5_pc_vol: 0.184
s5_em_5d_pct: 3.23
s5_div: -0.347
s5_wc_mat: 0.981
s5_updated: "2026-12-28"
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
wiki_state_hash: c713a5851970a653e5160303d464b6f8772fa16440070e48ee7e62efb1432be1
---

# L3Harris Technologies, Inc. (LHX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 51.13 / 75.57 |
| Market Cap | $51.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 274.75 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.627 / 0.147 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2796 / 0.2105 / 1.329 |
| Primary 0.45d Spread / OI / DTE | 32.04% / 654 / 53 |
| 25d Skew Norm / 5d Delta | -0.0526 / -0.0608 |
| 25d Call Wing (Spread / OI) | 49.60% / 4465.0 |
| 25d Put Wing (Spread / OI) | 73.68% / 99.0 |
| Risk Note |  | convexity_gate: spread 32.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 31, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (4.17%), JEDI (1.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[GD]], [[LDOS]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 33.24% | 4.15 | 0.1837 | 3.23% | -0.3468 | 0.981 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** LHX shows unusual volume drop: 576.31K vs 1.19M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LHX price up 3.1% with significantly lower volume (0 vs 1.17M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $324.48 was 25% above LHX's recorded price of $257.97 (21 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.981)
- [MODIFIED] Investors should carefully review and consider the information regarding certain factors that could materially affect our business, results of operations, financial condition, cash flows and equity as
<!-- STAGE5_END -->
