---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 31.04
quant_composite_score: 65.52
market_cap: 2085503700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 51.77
s5_dtc: 4.16
s5_pc_vol: 2.626
s5_em_5d_pct: 12.99
s5_div: 0.192
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 55522172df912229ab92819bf0c1726c76f0f720b95f4e78e4ba6acc3ebcb8a7
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.04 / 65.52 |
| Market Cap | $2.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.648 / 0.375 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9465 / 1.0985 / 0.862 |
| Primary 0.45d Spread / OI / DTE | 19.35% / 127 / 36 |
| 25d Skew Norm / 5d Delta | 0.2840 / N/A |
| 25d Call Wing (Spread / OI) | 120.00% / 124.0 |
| 25d Put Wing (Spread / OI) | 75.00% / 159.0 |
| Risk Note |  | convexity_gate: spread 19.4% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (3.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 51.77% | 4.16 | 2.6263 | 12.99% | 0.1921 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.51 was 164% above ALM's recorded price of $7.74 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALM surged to 229% of volume, well above its 20-day avg of 19%
- **[high] `mentions_3std_deviation`:** ALM Mentions is significantly above, 5.4 standard deviations above baseline (current: 24.00, baseline: 3.57)
<!-- STAGE5_END -->
