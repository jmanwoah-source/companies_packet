---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 18.08
quant_composite_score: 59.04
market_cap: 20109699960.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 45.17
s5_dtc: 3.5
s5_pc_vol: 0.151
s5_em_5d_pct: 4.06
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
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
wiki_state_hash: bcd6cc34e87ded89ccbf05c1d397d3fd28fd6089c2991f60c0391015bb1c8bd7
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.08 / 59.04 |
| Market Cap | $20.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 192.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.584 / 0.428 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3224 / 0.3050 / 1.057 |
| Primary 0.45d Spread / OI / DTE | 67.77% / 3 / 50 |
| 25d Skew Norm / 5d Delta | 0.0192 / N/A |
| 25d Call Wing (Spread / OI) | 137.93% / 7.0 |
| 25d Put Wing (Spread / OI) | 129.03% / 21.0 |
| Risk Note |  | convexity_gate: spread 67.8%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-03-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (5.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 45.17% | 3.5 | 0.1515 | 4.06% | None | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** SBAC price down 2.4% with lower than average volume (541.03K vs 869.53K average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** SBAC shows unusual volume drop: 410.89K vs 889.73K average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 95th percentile of its 1-year range (7.18): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
