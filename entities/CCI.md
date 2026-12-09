---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -65.3
quant_composite_score: 17.35
market_cap: 36548834135.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.41
s5_sv_pct: 39.09
s5_dtc: 2.19
s5_pc_vol: 1.667
s5_em_5d_pct: 4.06
s5_div: 0.233
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 850068cd7643ec9a8fdf608ad0d13ab04961e474859052fb704ff3a620886d5b
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.30 / 17.35 |
| Market Cap | $36.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.187 / 0.850 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2874 / 0.3147 / 0.913 |
| Primary 0.45d Spread / OI / DTE | 51.24% / 314 / 37 |
| 25d Skew Norm / 5d Delta | 0.2898 / N/A |
| 25d Call Wing (Spread / OI) | 48.65% / 382.0 |
| 25d Put Wing (Spread / OI) | 32.84% / 942.0 |
| Risk Note |  | convexity_gate: spread 51.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.41 | 39.09% | 2.19 | 1.6667 | 4.06% | 0.2333 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 170% of volume, well above its 20-day avg of 19%
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,527 contracts, 33% of all call open interest. Large walls often act as reference levels into expiry.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CCI surged to 136% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
