---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 60.79
quant_composite_score: 80.4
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
s5_d30: 8.03
s5_sv_pct: 52.97
s5_dtc: 2.03
s5_pc_vol: 0.154
s5_em_5d_pct: 8.25
s5_div: 0.77
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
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
wiki_state_hash: 07c9de0e70af4c363e753eb40d0755ad00ab1ddff1278bf3da5e0b0070b7f236
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.79 / 80.40 |
| Market Cap | $4.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 294.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.813 / 0.213 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5331 / 0.6895 / 0.773 |
| Primary 0.45d Spread / OI / DTE | 96.30% / 2 / 38 |
| 25d Skew Norm / 5d Delta | 0.0385 / -0.0113 |
| 25d Call Wing (Spread / OI) | 196.75% / 4.0 |
| 25d Put Wing (Spread / OI) | 83.43% / 5.0 |
| Risk Note |  | convexity_gate: spread 96.3%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 52.97% | 2.03 | 0.1538 | 8.25% | 0.77 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.00 was 28% above MYRG's recorded price of $278.91 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MYRG surged to 89% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** MYRG sentiment reads bullish (1.00) while the share price fell 5.2% on Dec 6
<!-- STAGE5_END -->
