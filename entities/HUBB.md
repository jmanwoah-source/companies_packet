---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 57.92
quant_composite_score: 78.96
market_cap: 23004359000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 53.62
s5_dtc: 6.17
s5_pc_vol: 0.818
s5_em_5d_pct: 4.74
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 145f204936eeca55023500e0694f84122968fe40f6d76cb064d64bcfb3beabd2
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.92 / 78.96 |
| Market Cap | $23.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 435.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.864 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3702 / 0.4639 / 0.798 |
| Primary 0.45d Spread / OI / DTE | 38.73% / 0 / 60 |
| 25d Skew Norm / 5d Delta | 0.1145 / -0.0541 |
| 25d Call Wing (Spread / OI) | 78.26% / 0.0 |
| 25d Put Wing (Spread / OI) | 43.30% / 0.0 |
| Risk Note |  | convexity_gate: spread 38.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.62%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 53.62% | 6.17 | 0.8182 | 4.74% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 1.8% on Dec 17
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.1% with significantly lower volume (0 vs 507.19K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $529.85 was 28% above HUBB's recorded price of $411.92 (13 analysts)
<!-- STAGE5_END -->
