---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 22.67
quant_composite_score: 61.34
market_cap: 18828368400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 42.64
s5_dtc: 3.46
s5_pc_vol: 0.006
s5_em_5d_pct: 4.61
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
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
wiki_state_hash: 0747efa3eb6c4a3307828cbae518f8be097d93de87283e4423fe4175aac19a2d
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.67 / 61.34 |
| Market Cap | $18.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 180.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.632 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3507 / 0.3865 / 0.907 |
| Primary 0.45d Spread / OI / DTE | 38.85% / 11 / 30 |
| 25d Skew Norm / 5d Delta | 0.0499 / 0.0717 |
| 25d Call Wing (Spread / OI) | 135.48% / 38.0 |
| 25d Put Wing (Spread / OI) | 87.32% / 4.0 |
| Risk Note |  | convexity_gate: spread 38.8%; OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 42.64% | 3.46 | 0.0062 | 4.61% | None | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 24% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 96th percentile of its 1-year range (13.00): put activity is unusually heavy relative to this stock's own history.
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
<!-- STAGE5_END -->
