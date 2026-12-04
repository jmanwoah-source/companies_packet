---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -17.11
quant_composite_score: 41.45
market_cap: 4033556000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.99
s5_sv_pct: 54.13
s5_dtc: 7.77
s5_pc_vol: 0.23
s5_em_5d_pct: 6.67
s5_div: -0.194
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 72387e6f870d1d2815b15195ccb60cd1d778f6dc9f5603538e7589ff3ec19f5c
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.11 / 41.45 |
| Market Cap | $4.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 103.16 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.431 / 0.578 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.99 | 54.13% | 7.77 | 0.2304 | 6.67% | -0.1944 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 27% above BDC's $113.62 price on Dec 4 (6 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 32% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** BDC price up 4.0% with significantly lower volume (133.72K vs 374.66K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
