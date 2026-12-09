---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -46.16
quant_composite_score: 26.92
market_cap: 12470819254.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.18
s5_sv_pct: 44.75
s5_dtc: 2.69
s5_pc_vol: 0.09
s5_em_5d_pct: 4.68
s5_div: -0.127
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: cfe7bc09156620e10f4663bcebd300ae5167d3d4d6fe9f20a7b5a477cb12d624
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.16 / 26.92 |
| Market Cap | $12.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.178 / 0.603 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3971 / 0.3361 / 1.181 |
| Primary 0.45d Spread / OI / DTE | 146.15% / 614 / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 179.49% / 345.0 |
| Risk Note |  | convexity_gate: spread 146.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.26%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.18 | 44.75% | 2.69 | 0.0901 | 4.68% | -0.1273 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADSK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 35% above TRMB's recorded price of $54.76 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 165% of volume, well above its 20-day avg of 13%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 256% of volume, well above its 20-day avg of 12%
<!-- STAGE5_END -->
