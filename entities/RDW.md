---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -68.73
quant_composite_score: 15.64
market_cap: 1716502340.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -41.39
s5_sv_pct: 39.49
s5_dtc: 3.0
s5_pc_vol: 0.368
s5_em_5d_pct: 10.93
s5_div: -0.083
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3700f6a7260967cb6b375f5a3d74f29a33c49e6aaaff4c029393934670579a48
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.73 / 15.64 |
| Market Cap | $1.72B (Sweet Spot $2B-$80B: No) |
| Price | 6.86 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.228 / 0.944 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7809 / 1.0133 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 1381 / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 33.33% / 610.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.42%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -41.39 | 39.49% | 3.0 | 0.3678 | 10.93% | -0.0825 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.60 was 73% above RDW's recorded price of $6.69 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 87% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 130% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
