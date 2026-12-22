---
ticker: PWR
name: "Quanta Services, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -17.78
quant_composite_score: 41.11
market_cap: 99146972770.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.58
s5_sv_pct: 54.47
s5_dtc: 2.53
s5_pc_vol: 0.25
s5_em_5d_pct: 6.67
s5_div: -0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9052a170e5147e6a181ecabeff7bae0b7836ce113402d64223c2af8073793b11
---

# Quanta Services, Inc. (PWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.78 / 41.11 |
| Market Cap | $99.15B (Sweet Spot $2B-$80B: No) |
| Price | 658.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.526 / 0.679 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4746 / 0.7005 / 0.677 |
| Primary 0.45d Spread / OI / DTE | 11.81% / 119 / 59 |
| 25d Skew Norm / 5d Delta | 0.0999 / -0.0284 |
| 25d Call Wing (Spread / OI) | 19.11% / 132.0 |
| 25d Put Wing (Spread / OI) | 16.11% / 216.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (9.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.58 | 54.47% | 2.53 | 0.2502 | 6.67% | -0.1117 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PWR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PWR price up 7.7% with significantly lower volume (0 vs 1.49M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $763.02 was 25% above PWR's recorded price of $606.01 (31 analysts)
<!-- STAGE5_END -->
