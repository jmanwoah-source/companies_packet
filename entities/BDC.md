---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -63.84
quant_composite_score: 18.08
market_cap: 3963958000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.99
s5_sv_pct: 40.4
s5_dtc: 9.96
s5_pc_vol: 0.889
s5_em_5d_pct: 6.81
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 8d5fc897944ba17361b1e30ae56174ae0ad87b7139f97f18944e721fd806c1ac
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -63.84 / 18.08 |
| Market Cap | $3.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 101.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.293 / 0.935 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4580 / 0.6880 / 0.666 |
| Primary 0.45d Spread / OI / DTE | 58.82% / 0 / 29 |
| 25d Skew Norm / 5d Delta | 0.0524 / 0.0915 |
| 25d Call Wing (Spread / OI) | 166.67% / 1.0 |
| 25d Put Wing (Spread / OI) | 116.67% / 2.0 |
| Risk Note |  | convexity_gate: spread 58.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.99 | 40.4% | 9.96 | 0.8889 | 6.81% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $142.50 was 43% above BDC's recorded price of $99.22 (6 analysts)
- **[medium] `price_sentiment_divergence`:** BDC price up 2.8% with significantly lower volume (0 vs 453.82K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** BDC price down 3.6% with significantly lower volume (0 vs 448.61K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
