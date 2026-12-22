---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -72.85
quant_composite_score: 13.57
market_cap: 123891623620.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 44.37
s5_sv_pct: 30.79
s5_dtc: 2.82
s5_pc_vol: 3.572
s5_em_5d_pct: 4.61
s5_div: -0.154
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: ca639763bafb9e561cbbace8a4dbbc27b4cbe996c775985eda6093768b0be79d
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.85 / 13.57 |
| Market Cap | $123.89B (Sweet Spot $2B-$80B: No) |
| Price | 156.34 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.184 / 0.971 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3670 / 0.3635 / 1.010 |
| Primary 0.45d Spread / OI / DTE | 7.95% / 3884 / 59 |
| 25d Skew Norm / 5d Delta | 0.0798 / -0.0245 |
| 25d Call Wing (Spread / OI) | 9.69% / 2084.0 |
| 25d Put Wing (Spread / OI) | 6.52% / 2237.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 44.37 | 30.79% | 2.82 | 3.5721 | 4.61% | -0.1542 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.70 was 52% above BA's recorded price of $152.20 (27 analysts)
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 99th percentile of its 1-year range (3.57): put activity is unusually heavy relative to this stock's own history.
- **[medium] `mention_anomaly`:** BA experiencing significant mention volume spike: 231 mentions (3.9σ above its recent baseline)
<!-- STAGE5_END -->
