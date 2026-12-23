---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 8.84
quant_composite_score: 54.42
market_cap: 19652827460.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 36.8
s5_dtc: 3.46
s5_pc_vol: 0.067
s5_em_5d_pct: 4.19
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 85881c7f14f82a89a8d4f5711fed5860e22bddf3ae09779cdb1b82c960e22f9f
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.84 / 54.42 |
| Market Cap | $19.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 188.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.425 / 0.349 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3235 / 0.2798 / 1.156 |
| Primary 0.45d Spread / OI / DTE | 50.34% / 0 / 58 |
| 25d Skew Norm / 5d Delta | -0.0096 / 0.1501 |
| 25d Call Wing (Spread / OI) | 150.00% / 8.0 |
| 25d Put Wing (Spread / OI) | 123.53% / 3.0 |
| Risk Note |  | convexity_gate: spread 50.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 36.8% | 3.46 | 0.0674 | 4.19% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMT]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 24% of volume, well above its 20-day avg of 16%
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
<!-- STAGE5_END -->
