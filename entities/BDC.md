---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -33.82
quant_composite_score: 33.09
market_cap: 4062490000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.35
s5_sv_pct: 48.28
s5_dtc: 8.46
s5_pc_vol: 0.033
s5_em_5d_pct: 6.46
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ed993106f0150ec0a48457fca04a0c79bfd5bed44d4a3cf5aa44d8b938cb440a
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -33.82 / 33.09 |
| Market Cap | $4.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 103.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.368 / 0.667 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4995 / 0.5119 / 0.976 |
| Primary 0.45d Spread / OI / DTE | 54.87% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0070 / N/A |
| 25d Call Wing (Spread / OI) | 110.68% / 0.0 |
| 25d Put Wing (Spread / OI) | 108.26% / 0.0 |
| Risk Note |  | convexity_gate: spread 54.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.35 | 48.28% | 8.46 | 0.0333 | 6.46% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $142.50 was 40% above BDC's recorded price of $101.61 (6 analysts)
- **[medium] `sentiment_price_divergence`:** BDC sentiment reads bullish (1.00) while the share price fell 2.6% on Dec 29
- **[medium] `price_sentiment_divergence`:** BDC price down 2.6% with significantly lower volume (0 vs 446.62K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
