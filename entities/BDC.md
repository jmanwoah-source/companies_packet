---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -70.97
quant_composite_score: 14.51
market_cap: 4385847000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 55.32
s5_dtc: 7.77
s5_pc_vol: 0.299
s5_em_5d_pct: 7.15
s5_div: -0.583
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
wiki_state_hash: df2469638b0412f88b33825892260bfc15b237efbb0b2d672233e2ce22c7965c
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.97 / 14.51 |
| Market Cap | $4.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.224 / 0.978 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4763 / 0.6412 / 0.743 |
| Primary 0.45d Spread / OI / DTE | 62.96% / 0 / 37 |
| 25d Skew Norm / 5d Delta | 0.1549 / N/A |
| 25d Call Wing (Spread / OI) | 145.10% / 12.0 |
| 25d Put Wing (Spread / OI) | 139.62% / 1.0 |
| Risk Note |  | convexity_gate: spread 63.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 55.32% | 7.77 | 0.2987 | 7.15% | -0.5833 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 39% above BDC's recorded price of $104.28 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 326% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 144% of volume, well above its 20-day avg of 22%
<!-- STAGE5_END -->
