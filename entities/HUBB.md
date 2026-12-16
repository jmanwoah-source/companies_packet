---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 32.41
quant_composite_score: 66.21
market_cap: 22689462400.0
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
s5_sv_pct: 47.69
s5_dtc: 6.17
s5_pc_vol: 0.593
s5_em_5d_pct: 5.02
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 262ae2a738f88dd6c6ae97e54246cdf20affc533238f39f951d8034d32b25efc
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.41 / 66.21 |
| Market Cap | $22.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 429.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.726 / 0.440 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3540 / 0.4549 / 0.778 |
| Primary 0.45d Spread / OI / DTE | 36.36% / 0 / 30 |
| 25d Skew Norm / 5d Delta | 0.1686 / 0.0119 |
| 25d Call Wing (Spread / OI) | 83.76% / 34.0 |
| 25d Put Wing (Spread / OI) | 106.25% / 17.0 |
| Risk Note |  | convexity_gate: spread 36.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 47.69% | 6.17 | 0.5932 | 5.02% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $529.85 was 28% above HUBB's recorded price of $411.92 (13 analysts)
- **[medium] `price_sentiment_divergence`:** HUBB price down 2.8% with lower than average volume (355.88K vs 509.14K average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** HUBB price down 5.4% with significantly lower volume (0 vs 541.31K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
