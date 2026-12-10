---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -61.5
quant_composite_score: 19.25
market_cap: 100425610116.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -21.34
s5_sv_pct: 29.32
s5_dtc: 2.45
s5_pc_vol: 1.028
s5_em_5d_pct: 4.13
s5_div: -0.07
s5_wc_mat: 0.136
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 1d05443594540d52be3fac4c5240bc06857921ed31f8da08cd590428a3fed026
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.50 / 19.25 |
| Market Cap | $100.43B (Sweet Spot $2B-$80B: No) |
| Price | 1014.52 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.206 / 0.816 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3261 / 0.2938 / 1.110 |
| Primary 0.45d Spread / OI / DTE | 5.13% / 5 / 36 |
| 25d Skew Norm / 5d Delta | 0.0739 / N/A |
| 25d Call Wing (Spread / OI) | 37.72% / 39.0 |
| 25d Put Wing (Spread / OI) | 43.37% / 1.0 |
| Risk Note |  | convexity_gate: OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.34 | 29.32% | 2.45 | 1.0282 | 4.13% | -0.07 | 0.136 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 107% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `price_sentiment_divergence`:** EQIX price up 2.2% with lower than average volume (466.66K vs 778.55K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
