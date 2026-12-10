---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 19.31
quant_composite_score: 59.65
market_cap: 172687298870.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.18
s5_sv_pct: 46.48
s5_dtc: 3.29
s5_pc_vol: 1.33
s5_em_5d_pct: 11.27
s5_div: 0.232
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 79923c9ab668900a109ec2cb8bec9800680b8c2d4e756d78025c06454c88f24e
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.31 / 59.65 |
| Market Cap | $172.69B (Sweet Spot $2B-$80B: No) |
| Price | 161.39 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.522 / 0.355 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8436 / 1.1661 / 0.723 |
| Primary 0.45d Spread / OI / DTE | 13.81% / 2715 / 36 |
| 25d Skew Norm / 5d Delta | 0.0965 / 0.0491 |
| 25d Call Wing (Spread / OI) | 37.74% / 1461.0 |
| 25d Put Wing (Spread / OI) | 11.32% / 2038.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.91%), QTUM (0.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.18 | 46.48% | 3.29 | 1.3299 | 11.27% | 0.2322 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $269.11 was 67% above ARM's recorded price of $161.14 (40 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 71% of volume, well above its 20-day avg of 21%
- **[medium] `options_skew_extreme`:** ARM 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
