---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 29.36
quant_composite_score: 64.68
market_cap: 18828368400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.07
s5_sv_pct: 57.08
s5_dtc: 3.46
s5_pc_vol: 13.0
s5_em_5d_pct: 4.68
s5_div: 0.408
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: 561c579d7b47267636d9f12cc3a025a87401b87ecc994d8e36da703c815ee14f
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.36 / 64.68 |
| Market Cap | $18.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 180.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.758 / 0.501 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3339 / 0.3809 / 0.877 |
| Primary 0.45d Spread / OI / DTE | 69.09% / 11 / 31 |
| 25d Skew Norm / 5d Delta | 0.0461 / 0.1705 |
| 25d Call Wing (Spread / OI) | 168.63% / 38.0 |
| 25d Put Wing (Spread / OI) | 129.82% / 13.0 |
| Risk Note |  | convexity_gate: spread 69.1%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.07 | 57.08% | 3.46 | 13.0 | 4.68% | 0.4083 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 24% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 96th percentile of its 1-year range (13.00): put activity is unusually heavy relative to this stock's own history.
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
<!-- STAGE5_END -->
