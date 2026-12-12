---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -52.04
quant_composite_score: 23.98
market_cap: 3963958000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.63
s5_sv_pct: 46.3
s5_dtc: 9.96
s5_pc_vol: 1.0
s5_em_5d_pct: 7.22
s5_div: -0.7
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 392e738f548f501f22fd4a7172dfcc113596c3e4330e039c9d95752c0e90d2f4
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.04 / 23.98 |
| Market Cap | $3.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.850 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4752 / 0.6765 / 0.702 |
| Primary 0.45d Spread / OI / DTE | 81.32% / 0 / 35 |
| 25d Skew Norm / 5d Delta | -0.0391 / N/A |
| 25d Call Wing (Spread / OI) | 184.42% / 1.0 |
| 25d Put Wing (Spread / OI) | 138.98% / 1.0 |
| Risk Note |  | convexity_gate: spread 81.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.63 | 46.3% | 9.96 | 1.0 | 7.22% | -0.7 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 43% above BDC's recorded price of $101.21 (6 analysts)
- **[medium] `price_sentiment_divergence`:** BDC price down 5.5% with significantly lower volume (0 vs 450.42K average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 301% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
