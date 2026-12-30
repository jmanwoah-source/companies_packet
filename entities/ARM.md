---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 31.46
quant_composite_score: 65.73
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
s5_d30: -29.16
s5_sv_pct: 43.72
s5_dtc: 4.34
s5_pc_vol: 1.341
s5_em_5d_pct: 9.21
s5_div: 0.094
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: ac82fdff00789c89819ec7c53c417f5baa9fc9b8fc0feb3a7bae3164d9663e86
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.46 / 65.73 |
| Market Cap | $197.73B (Sweet Spot $2B-$80B: No) |
| Price | 184.79 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.708 / 0.431 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7509 / 0.8441 / 0.890 |
| Primary 0.45d Spread / OI / DTE | 9.49% / 962 / 51 |
| 25d Skew Norm / 5d Delta | 0.0269 / -0.0080 |
| 25d Call Wing (Spread / OI) | 11.02% / 690.0 |
| 25d Put Wing (Spread / OI) | 10.31% / 566.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: QTUM (1.28%), SMH (1.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.16 | 43.72% | 4.34 | 1.3415 | 9.21% | 0.0938 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $264.91 was 47% above ARM's recorded price of $179.79 (40 analysts)
- **[medium] `price_sentiment_divergence`:** ARM price down 3.9% with significantly lower volume (0 vs 5.16M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARM surged to 35% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
