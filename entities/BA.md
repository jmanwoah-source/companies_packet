---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -70.05
quant_composite_score: 14.98
market_cap: 128551229267.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.44
s5_sv_pct: 42.49
s5_dtc: 2.54
s5_pc_vol: 1.035
s5_em_5d_pct: 4.06
s5_div: -0.074
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: d555d81534b3b78baa6874ea1af4a2994f9e69b3caca2cd64edb0c33a221f5a2
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.05 / 14.98 |
| Market Cap | $128.55B (Sweet Spot $2B-$80B: No) |
| Price | 162.22 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.207 / 0.945 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3557 / 0.3317 / 1.073 |
| Primary 0.45d Spread / OI / DTE | 9.09% / 4232 / 53 |
| 25d Skew Norm / 5d Delta | 0.0517 / -0.0347 |
| 25d Call Wing (Spread / OI) | 6.56% / 5313.0 |
| 25d Put Wing (Spread / OI) | 7.69% / 2892.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 29, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.44 | 42.49% | 2.54 | 1.0354 | 4.06% | -0.0742 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $229.75 was 41% above BA's recorded price of $162.22 (28 analysts)
- **[medium] `volume_drop_anomaly`:** BA shows unusual volume drop: 2.92M vs 8.49M average (0.3x normal), indicating decreased interest or consolidation phase
- **[high] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 99th percentile of its 1-year range (3.73): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
