---
ticker: ALM
name: "Almonty Industries Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 40.69
quant_composite_score: 70.34
market_cap: 2085503700.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 38.73
s5_sv_pct: 56.63
s5_dtc: 4.62
s5_pc_vol: 0.141
s5_em_5d_pct: 12.03
s5_div: 0.194
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: a7b3c1a976fbf452cd7965bdb99d38b0fa92479ac168cda0392e73c0cba85e5b
---

# Almonty Industries Inc. (ALM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.69 / 70.34 |
| Market Cap | $2.09B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.636 / 0.269 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 171.43% / 572.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (3.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 38.73 | 56.63% | 4.62 | 0.1405 | 12.03% | 0.1935 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $20.60 was 184% above ALM's recorded price of $7.25 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALM surged to 86% of volume, well above its 20-day avg of 19%
- **[high] `mentions_3std_deviation`:** ALM Mentions is significantly above, 5.8 standard deviations above baseline (current: 17.00, baseline: 2.87)
<!-- STAGE5_END -->
