---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -35.62
quant_composite_score: 32.19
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
s5_d30: 10.74
s5_sv_pct: 48.06
s5_dtc: 8.46
s5_pc_vol: 6.5
s5_em_5d_pct: 5.98
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 3455b191f510f6d4e2319d52a946835eb2e069fb4a48d5984943d24c67d0c68f
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.62 / 32.19 |
| Market Cap | $4.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 103.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.378 / 0.694 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4853 / 0.5329 / 0.911 |
| Primary 0.45d Spread / OI / DTE | 59.79% / 0 / 52 |
| 25d Skew Norm / 5d Delta | -0.0354 / -0.0861 |
| 25d Call Wing (Spread / OI) | 95.15% / 0.0 |
| 25d Put Wing (Spread / OI) | 71.90% / 1.0 |
| Risk Note |  | convexity_gate: spread 59.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.74 | 48.06% | 8.46 | 6.5 | 5.98% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $142.50 was 35% above BDC's recorded price of $105.44 (6 analysts)
- **[medium] `options_pc_ratio_extreme`:** BDC put/call volume ratio reached the 97th percentile of its 1-year range (6.50): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** BDC shows unusual volume drop: 205.74K vs 463.82K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
