---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 43.27
quant_composite_score: 71.64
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
s5_d30: -8.03
s5_sv_pct: 41.35
s5_dtc: 5.35
s5_pc_vol: 0.016
s5_em_5d_pct: 8.25
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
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
wiki_state_hash: 62f3a3a5f4fc4aefd5b44757b414b6a0de9766f86a933c725e7cbff46ff8dd32
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 43.27 / 71.64 |
| Market Cap | $4.59B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.756 / 0.362 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5484 / 0.9306 / 0.589 |
| Primary 0.45d Spread / OI / DTE | 77.55% / 95 / 46 |
| 25d Skew Norm / 5d Delta | 0.0954 / N/A |
| 25d Call Wing (Spread / OI) | 73.42% / 26.0 |
| 25d Put Wing (Spread / OI) | 161.29% / 3.0 |
| Risk Note |  | convexity_gate: spread 77.6%; OI 95 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-10 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.60%), SHLD (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 41.35% | 5.35 | 0.0164 | 8.25% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $105.92 sits 40% above current price $75.36 for MRCY (12 analysts)
- **[medium] `sentiment_price_divergence`:** MRCY sentiment reads bearish (-0.50) while the share price rose 3.1% on Nov 27
- **[medium] `options_skew_extreme`:** MRCY 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
