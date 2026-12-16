---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 30.79
quant_composite_score: 65.39
market_cap: 9359411505.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 39.97
s5_dtc: 5.77
s5_pc_vol: 0.252
s5_em_5d_pct: 6.6
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: f2e97afb9bce32b3bf472b3e489b5247b1125fc9a537d1e452074612979a2796
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.79 / 65.39 |
| Market Cap | $9.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 368.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.713 / 0.442 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4460 / 0.6176 / 0.722 |
| Primary 0.45d Spread / OI / DTE | 27.96% / 52 / 30 |
| 25d Skew Norm / 5d Delta | 0.0697 / -0.0157 |
| 25d Call Wing (Spread / OI) | 53.59% / 0.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 28.0%; OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 39.97% | 5.77 | 0.2516 | 6.6% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.00 was 32% above LFUS's recorded price of $359.77 (6 analysts)
- **[medium] `sentiment_price_divergence`:** LFUS sentiment reads bullish (0.50) while the share price fell 0.6% on Dec 15
- **[medium] `price_sentiment_divergence`:** LFUS price down 4.9% with lower than average volume (155.99K vs 207.16K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
