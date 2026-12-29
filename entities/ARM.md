---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 34.81
quant_composite_score: 67.41
market_cap: 197725299815.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 45.75
s5_dtc: 4.34
s5_pc_vol: 1.738
s5_em_5d_pct: 9.14
s5_div: 0.057
s5_wc_mat: null
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 1b6a3562015c889b7f285a128480aa5a2251faf4f29444186debebea042653bf
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 34.81 / 67.41 |
| Market Cap | $197.73B (Sweet Spot $2B-$80B: No) |
| Price | 184.79 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.721 / 0.412 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7262 / 0.8294 / 0.876 |
| Primary 0.45d Spread / OI / DTE | 10.76% / 933 / 52 |
| 25d Skew Norm / 5d Delta | 0.0202 / -0.0147 |
| 25d Call Wing (Spread / OI) | 14.55% / 319.0 |
| 25d Put Wing (Spread / OI) | 12.12% / 3619.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.28%), SMH (1.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 45.75% | 4.34 | 1.738 | 9.14% | 0.0565 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $264.91 was 41% above ARM's recorded price of $187.12 (40 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 35% of volume, well above its 20-day avg of 20%
- **[medium] `volume_drop_anomaly`:** ARM shows unusual volume drop: 2.40M vs 5.25M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
