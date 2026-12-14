---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -47.53
quant_composite_score: 26.23
market_cap: 3963958000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 44.48
s5_dtc: 9.96
s5_pc_vol: 1.471
s5_em_5d_pct: 6.74
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 00707e6270a0e24f38e89c9387700d10eb497514e25a5fc4ee7a845563f5b023
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.53 / 26.23 |
| Market Cap | $3.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.410 / 0.850 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4887 / 0.6739 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 70.06% / 0 / 32 |
| 25d Skew Norm / 5d Delta | -0.0600 / -0.2149 |
| 25d Call Wing (Spread / OI) | 194.20% / 1.0 |
| 25d Put Wing (Spread / OI) | 183.10% / 2.0 |
| Risk Note |  | convexity_gate: spread 70.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 44.48% | 9.96 | 1.4706 | 6.74% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 43% above BDC's recorded price of $101.38 (6 analysts)
- **[medium] `price_sentiment_divergence`:** BDC price down 5.5% with significantly lower volume (0 vs 450.42K average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 301% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
