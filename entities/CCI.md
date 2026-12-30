---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -44.24
quant_composite_score: 27.88
market_cap: 39097466457.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 48.61
s5_dtc: 4.19
s5_pc_vol: 0.282
s5_em_5d_pct: 3.65
s5_div: 0.233
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c25fa367eefc3ae1dfaac4fb4795edc0974c5162d1af00b5c48840c4f96bcc55
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.24 / 27.88 |
| Market Cap | $39.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.246 / 0.650 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3273 / 0.2216 / 1.477 |
| Primary 0.45d Spread / OI / DTE | 20.51% / 31 / 51 |
| 25d Skew Norm / 5d Delta | -0.0247 / -0.0514 |
| 25d Call Wing (Spread / OI) | 16.22% / 75.0 |
| 25d Put Wing (Spread / OI) | 37.04% / 49.0 |
| Risk Note |  | convexity_gate: spread 20.5%; OI 31 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (11.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 48.61% | 4.19 | 0.2817 | 3.65% | 0.2333 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** CCI shows unusual volume drop: 1.04M vs 3.01M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** CCI price up 2.2% with significantly lower volume (0 vs 2.89M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
