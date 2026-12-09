---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 57.9
quant_composite_score: 78.95
market_cap: 4579448400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 66.17
s5_dtc: 2.03
s5_pc_vol: 1.0
s5_em_5d_pct: 8.04
s5_div: 0.778
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 68a1001b5e65af51b34ef85795796d4297013f324f952313ef39fdf352c1c9f4
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.90 / 78.95 |
| Market Cap | $4.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 294.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.818 / 0.256 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5037 / 0.6592 / 0.764 |
| Primary 0.45d Spread / OI / DTE | 85.71% / 5 / 37 |
| 25d Skew Norm / 5d Delta | 0.1898 / N/A |
| 25d Call Wing (Spread / OI) | 183.05% / 15.0 |
| 25d Put Wing (Spread / OI) | 125.93% / 3.0 |
| Risk Note |  | convexity_gate: spread 85.7%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 66.17% | 2.03 | 1.0 | 8.04% | 0.7778 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.00 was 29% above MYRG's recorded price of $275.65 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MYRG surged to 117% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** MYRG sentiment reads bullish (1.00) while the share price fell 5.2% on Dec 6
<!-- STAGE5_END -->
