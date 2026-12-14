---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 44.5
quant_composite_score: 72.25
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
s5_d30: 4.01
s5_sv_pct: 40.63
s5_dtc: 6.17
s5_pc_vol: 10.182
s5_em_5d_pct: 5.23
s5_div: 0.108
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f4d61c84f3c971c53ae6b9583b038d74f414b4970b2c882717c2a9a1e059a844
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.50 / 72.25 |
| Market Cap | $22.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 429.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.793 / 0.386 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4000 / 0.4532 / 0.883 |
| Primary 0.45d Spread / OI / DTE | 27.27% / 0 / 32 |
| 25d Skew Norm / 5d Delta | -0.0023 / -0.2022 |
| 25d Call Wing (Spread / OI) | 75.97% / 205.0 |
| 25d Put Wing (Spread / OI) | 87.50% / 1.0 |
| Risk Note |  | convexity_gate: spread 27.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 40.63% | 6.17 | 10.1818 | 5.23% | 0.1085 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $532.15 was 27% above HUBB's recorded price of $418.48 (13 analysts)
- **[medium] `price_sentiment_divergence`:** HUBB price down 5.4% with significantly lower volume (0 vs 541.31K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 2.1% on Dec 8
<!-- STAGE5_END -->
