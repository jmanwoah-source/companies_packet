---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -78.52
quant_composite_score: 10.74
market_cap: 126688971908.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 12.96
s5_sv_pct: 37.41
s5_dtc: 2.82
s5_pc_vol: 1.176
s5_em_5d_pct: 4.95
s5_div: 0.287
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: eba6a8f241a1664c9829ebdce9ab35cd9abe7cdfbd63bd46cf1bea346e061e27
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.52 / 10.74 |
| Market Cap | $126.69B (Sweet Spot $2B-$80B: No) |
| Price | 159.87 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.075 / 0.975 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3474 / 0.3634 / 0.956 |
| Primary 0.45d Spread / OI / DTE | 4.76% / 779 / 31 |
| 25d Skew Norm / 5d Delta | 0.1134 / 0.0495 |
| 25d Call Wing (Spread / OI) | 8.56% / 4132.0 |
| 25d Put Wing (Spread / OI) | 7.04% / 6179.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 12.96 | 37.41% | 2.82 | 1.1764 | 4.95% | 0.2874 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.07 was 54% above BA's recorded price of $151.17 (27 analysts)
- **[high] `mentions_3std_deviation`:** BA Mentions is significantly above, 5.4 standard deviations above baseline (current: 218.00, baseline: 62.31)
- **[medium] `mention_anomaly`:** BA experiencing significant mention volume spike: 218 mentions (3.8σ above its recent baseline)
<!-- STAGE5_END -->
