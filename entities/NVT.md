---
ticker: NVT
name: "nVent Electric plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 24.04
quant_composite_score: 62.02
market_cap: 18113526545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 60.3
s5_dtc: 2.26
s5_pc_vol: 0.83
s5_em_5d_pct: 9.28
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 670d2fcaeb4bd02448ec4c729116eb09714932eb781ba79ed3dbd40917c4e70e
---

# nVent Electric plc (NVT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.04 / 62.02 |
| Market Cap | $18.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.567 / 0.358 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6277 / 0.6626 / 0.947 |
| Primary 0.45d Spread / OI / DTE | 58.82% / 109 / 35 |
| 25d Skew Norm / 5d Delta | 0.0734 / N/A |
| 25d Call Wing (Spread / OI) | 102.91% / 424.0 |
| 25d Put Wing (Spread / OI) | 86.13% / 80.0 |
| Risk Note |  | convexity_gate: spread 58.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-05 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[FPS]], [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 60.3% | 2.26 | 0.8295 | 9.28% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FPS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $188.72 was 72% above NVT's recorded price of $109.13 (18 analysts)
- **[medium] `price_sentiment_divergence`:** NVT price down 4.2% with significantly lower volume (0 vs 2.59M average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NVT surged to 144% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
