---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -56.72
quant_composite_score: 21.64
market_cap: 100425610116.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -32.13
s5_sv_pct: 31.03
s5_dtc: 2.13
s5_pc_vol: 1.588
s5_em_5d_pct: 4.33
s5_div: -0.042
s5_wc_mat: 0.136
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f6b0fcc24a87742890de9310c5845b441ce1347ea4a9e1fd2015a5b29b3bb4b1
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.72 / 21.64 |
| Market Cap | $100.43B (Sweet Spot $2B-$80B: No) |
| Price | 1014.52 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.233 / 0.780 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2940 / 0.2801 / 1.050 |
| Primary 0.45d Spread / OI / DTE | 18.69% / 11 / 37 |
| 25d Skew Norm / 5d Delta | 0.1241 / N/A |
| 25d Call Wing (Spread / OI) | 53.62% / 75.0 |
| 25d Put Wing (Spread / OI) | 36.95% / 2.0 |
| Risk Note |  | convexity_gate: OI 11 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -32.13 | 31.03% | 2.13 | 1.5878 | 4.33% | -0.0416 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DLR]], [[GDS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EQIX surged to 172% of volume, well above its 20-day avg of 14%
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 1.4% on Dec 7
- **[medium] `sentiment_price_divergence`:** EQIX sentiment reads bullish (0.50) while the share price fell 0.6% on Dec 7
<!-- STAGE5_END -->
