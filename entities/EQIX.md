---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -60.28
quant_composite_score: 19.86
market_cap: 100425610116.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.49
s5_sv_pct: 57.27
s5_dtc: 2.13
s5_pc_vol: 2.738
s5_em_5d_pct: 4.26
s5_div: 0.01
s5_wc_mat: 0.136
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 1a8a471a4b53a993bee6e65499c4da6193f2671290e3d867b5886f4189e6d139
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.28 / 19.86 |
| Market Cap | $100.43B (Sweet Spot $2B-$80B: No) |
| Price | 1014.52 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.213 / 0.806 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3228 / 0.3153 / 1.024 |
| Primary 0.45d Spread / OI / DTE | 19.97% / 24 / 38 |
| 25d Skew Norm / 5d Delta | 0.1137 / N/A |
| 25d Call Wing (Spread / OI) | 62.90% / 59.0 |
| 25d Put Wing (Spread / OI) | 38.75% / 6.0 |
| Risk Note |  | convexity_gate: spread 20.0%; OI 24 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.49 | 57.27% | 2.13 | 2.7381 | 4.26% | 0.0096 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 0.6% on Dec 7
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 85% of volume, well above its 20-day avg of 14%
- **[medium] `analyst_target_divergence`:** Analyst mean target $1234.88 sits 25% above current price $983.30 for EQIX (32 analysts)
<!-- STAGE5_END -->
