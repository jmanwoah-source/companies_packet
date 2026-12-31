---
ticker: ASX
name: "ASE Technology Holding Co., Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.29
quant_composite_score: 10.86
market_cap: 66230550454.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 18.54
s5_dtc: 1.42
s5_pc_vol: 0.676
s5_em_5d_pct: 8.39
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: d407116fff0cc44262c6083a4be7c66fd36c9f96dc64188979ac0d8849072abd
---

# ASE Technology Holding Co., Ltd. (ASX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.29 / 10.86 |
| Market Cap | $66.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.89 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.120 / 1.014 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6010 / 0.6467 / 0.929 |
| Primary 0.45d Spread / OI / DTE | 17.28% / 205 / 50 |
| 25d Skew Norm / 5d Delta | 0.0874 / N/A |
| 25d Call Wing (Spread / OI) | 37.50% / 1577.0 |
| 25d Put Wing (Spread / OI) | 23.73% / 403.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMKR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 18.54% | 1.42 | 0.676 | 8.39% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMKR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.99 was 73% above ASX's recorded price of $30.63 (3 analysts)
- **[medium] `options_oi_wall_concentration`:** ASX has a large call open-interest wall at the $37.50 strike for 2027-01-15: 17,418 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ASX surged to 12% of volume, well above its 20-day avg of 7%
<!-- STAGE5_END -->
