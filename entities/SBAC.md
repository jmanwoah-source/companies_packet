---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 17.93
quant_composite_score: 58.97
market_cap: 18828368400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 46.05
s5_dtc: 3.46
s5_pc_vol: 0.003
s5_em_5d_pct: 4.47
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4f42596e5717f367a8da565a61dd04986ce3cc2752263f68f57f9a41616dd1db
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.93 / 58.97 |
| Market Cap | $18.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 180.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.568 / 0.414 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3025 / 0.3011 / 1.005 |
| Primary 0.45d Spread / OI / DTE | 73.87% / 2 / 28 |
| 25d Skew Norm / 5d Delta | -0.1597 / -0.1888 |
| 25d Call Wing (Spread / OI) | 92.68% / 11.0 |
| 25d Put Wing (Spread / OI) | 153.15% / 0.0 |
| Risk Note |  | convexity_gate: spread 73.9%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 46.05% | 3.46 | 0.0028 | 4.47% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CCI]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 24% of volume, well above its 20-day avg of 16%
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
<!-- STAGE5_END -->
