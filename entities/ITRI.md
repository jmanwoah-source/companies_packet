---
ticker: ITRI
name: "Itron, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -26.82
quant_composite_score: 36.59
market_cap: 4396566496.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.2
s5_sv_pct: 83.08
s5_dtc: 11.5
s5_pc_vol: 0.0
s5_em_5d_pct: 4.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: a1743e2d8e96a894513751f9fa5bd6840e3f9fc1c49d725ff779cb29e7dbc67a
---

# Itron, Inc. (ITRI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -26.82 / 36.59 |
| Market Cap | $4.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 100.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.410 / 0.644 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3306 / 0.3387 / 0.976 |
| Primary 0.45d Spread / OI / DTE | 19.72% / 2 / 57 |
| 25d Skew Norm / 5d Delta | -0.0239 / 0.5346 |
| 25d Call Wing (Spread / OI) | 177.78% / 22.0 |
| 25d Put Wing (Spread / OI) | 84.93% / 30.0 |
| Risk Note |  | convexity_gate: spread 19.7%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.2 | 83.08% | 11.5 | 0.0 | 4.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $129.67 was 29% above ITRI's recorded price of $100.24 (9 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ITRI surged to 54% of volume, well above its 20-day avg of 23%
- **[medium] `options_skew_extreme`:** ITRI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
