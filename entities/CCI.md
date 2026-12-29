---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -49.06
quant_composite_score: 25.47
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
s5_d30: 6.05
s5_sv_pct: 33.42
s5_dtc: 4.19
s5_pc_vol: 0.379
s5_em_5d_pct: 3.44
s5_div: 0.233
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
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
wiki_state_hash: 4e34627ffbdd2145c1de127a775328279062e621018f03a15aca40d344d52b63
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.06 / 25.47 |
| Market Cap | $39.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.179 / 0.635 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3081 / 0.2169 / 1.420 |
| Primary 0.45d Spread / OI / DTE | 22.86% / 376 / 52 |
| 25d Skew Norm / 5d Delta | 0.0422 / 0.0155 |
| 25d Call Wing (Spread / OI) | 56.41% / 500.0 |
| 25d Put Wing (Spread / OI) | 45.16% / 144.0 |
| Risk Note |  | convexity_gate: spread 22.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.05 | 33.42% | 4.19 | 0.3793 | 3.44% | 0.2333 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** CCI shows unusual volume drop: 1.04M vs 3.01M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** CCI price up 2.2% with significantly lower volume (0 vs 2.89M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
