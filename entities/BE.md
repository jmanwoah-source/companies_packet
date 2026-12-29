---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 60.12
quant_composite_score: 80.06
market_cap: 62803393877.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.36
s5_sv_pct: 60.83
s5_dtc: 1.6
s5_pc_vol: 0.885
s5_em_5d_pct: 10.58
s5_div: 0.08
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9756e65ef44c696e965b6f77264711728eb16bb3e46f5904dcef3c3e51f8aae7
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.12 / 80.06 |
| Market Cap | $62.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 212.42 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.848 / 0.258 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8506 / 1.0965 / 0.776 |
| Primary 0.45d Spread / OI / DTE | 7.68% / 1681 / 52 |
| 25d Skew Norm / 5d Delta | 0.0363 / 0.0086 |
| 25d Call Wing (Spread / OI) | 6.38% / 1889.0 |
| 25d Put Wing (Spread / OI) | 6.65% / 3405.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.36 | 60.83% | 1.6 | 0.8846 | 10.58% | 0.0796 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ENPH]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $274.68 was 28% above BE's recorded price of $214.14 (25 analysts)
- **[medium] `options_pc_ratio_extreme`:** BE put/call volume ratio fell to the 4th percentile of its 1-year range (0.47): call activity is unusually dominant relative to this stock's own history.
- **[high] `company_kpi_trend`:** BE: Non-GAAP Basic EPS up 586.7% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
