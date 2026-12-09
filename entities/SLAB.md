---
ticker: SLAB
name: "Silicon Laboratories Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -56.34
quant_composite_score: 21.83
market_cap: 7412638870.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -43.4
s5_sv_pct: 51.21
s5_dtc: 4.42
s5_pc_vol: 3.726
s5_em_5d_pct: 1.86
s5_div: -0.264
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9285af75987af679b69d401d48204e389a848ed7c71b3d32400e2a4cb2529541
---

# Silicon Laboratories Inc. (SLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.34 / 21.83 |
| Market Cap | $7.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.04 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.233 / 0.775 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.4 | 51.21% | 4.42 | 3.7258 | 1.86% | -0.2635 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MCHP]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SLAB surged to 764% of volume, well above its 20-day avg of 19%
- **[medium] `short_interest_spike`:** Short interest in SLAB rose 30% to 2.22M shares (6.8% of float, ~4.4 days to cover)
- **[medium] `options_skew_extreme`:** SLAB 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
