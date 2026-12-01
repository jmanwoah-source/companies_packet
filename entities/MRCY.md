---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 35.25
quant_composite_score: 67.62
market_cap: 4591096992.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.78
s5_sv_pct: 47.79
s5_dtc: 5.35
s5_pc_vol: 0.0
s5_em_5d_pct: 8.39
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 51dd8625afff6e1347f4c6a464a80142c6938e334518307f61f61b4909ec657f
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 35.25 / 67.62 |
| Market Cap | $4.59B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.724 / 0.410 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5078 / 0.9306 / 0.546 |
| Primary 0.45d Spread / OI / DTE | 79.57% / 7 / 45 |
| 25d Skew Norm / 5d Delta | 0.3822 / N/A |
| 25d Call Wing (Spread / OI) | 122.08% / 7.0 |
| 25d Put Wing (Spread / OI) | 91.47% / 14.0 |
| Risk Note |  | convexity_gate: spread 79.6%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.60%), SHLD (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.78 | 47.79% | 5.35 | 0.0 | 8.39% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]], [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $105.92 sits 37% above current price $77.00 for MRCY (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 1st percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** MRCY price up 2.2% with lower than average volume (502.70K vs 696.86K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
