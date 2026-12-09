---
ticker: UMC
name: "United Microelectronics Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -87.69
quant_composite_score: 6.16
market_cap: 34521913474.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.05
s5_sv_pct: 48.52
s5_dtc: 2.12
s5_pc_vol: 0.049
s5_em_5d_pct: 7.97
s5_div: 0.023
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 748b792ccb716a807e70772a7688374c4d77f3d66bae590b993dd7d8831b0f1e
---

# United Microelectronics Corporation (UMC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -87.69 / 6.16 |
| Market Cap | $34.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.84 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.061 / 1.219 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6254 / 0.9786 / 0.639 |
| Primary 0.45d Spread / OI / DTE | 70.27% / 398 / 37 |
| 25d Skew Norm / 5d Delta | 0.1861 / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 1568.0 |
| 25d Put Wing (Spread / OI) | 47.62% / 911.0 |
| Risk Note |  | convexity_gate: spread 70.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.05 | 48.52% | 2.12 | 0.0494 | 7.97% | 0.0234 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TSEM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.90 was 26% above UMC's recorded price of $13.34 (5 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on UMC surged to 58% of volume, well above its 20-day avg of 13%
- **[medium] `volume_drop_anomaly`:** UMC shows unusual volume drop: 6.76M vs 14.98M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
