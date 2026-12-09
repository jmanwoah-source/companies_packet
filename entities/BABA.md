---
ticker: BABA
name: "Alibaba Group Holding Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 5.45
quant_composite_score: 52.73
market_cap: 212403662892.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.51
s5_sv_pct: 52.7
s5_dtc: 3.14
s5_pc_vol: 1.307
s5_em_5d_pct: 5.98
s5_div: -0.119
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/sympathy_lag
wiki_state_hash: 55efb1aff0d22da88a28c652b3b131b74ee08ee65ce7cda49b04ff3075512ab9
---

# Alibaba Group Holding Limited (BABA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 5.45 / 52.73 |
| Market Cap | $212.40B (Sweet Spot $2B-$80B: No) |
| Price | 85.38 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.559 / 0.513 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4375 / 0.4641 / 0.943 |
| Primary 0.45d Spread / OI / DTE | 10.26% / 7822 / 37 |
| 25d Skew Norm / 5d Delta | 0.0217 / -0.0432 |
| 25d Call Wing (Spread / OI) | 4.08% / 22850.0 |
| 25d Put Wing (Spread / OI) | 6.06% / 18763.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BIDU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.51 | 52.7% | 3.14 | 1.3066 | 5.98% | -0.1186 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BIDU]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $157.59 was 81% above BABA's recorded price of $86.95 (40 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BABA surged to 90% of volume, well above its 20-day avg of 16%
- **[medium] `volume_drop_anomaly`:** BABA shows unusual volume drop: 5.67M vs 11.70M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
