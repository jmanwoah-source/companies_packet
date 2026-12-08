---
ticker: ACHR
name: "Archer Aviation Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 11.78
quant_composite_score: 55.89
market_cap: 2645042660.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.23
s5_sv_pct: 62.44
s5_dtc: 4.19
s5_pc_vol: 0.811
s5_em_5d_pct: 11.55
s5_div: -0.164
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3a295c473121d1391042bbb6d0dfd09e787d02b0470de667b33008e98f5effda
---

# Archer Aviation Inc. (ACHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 11.78 / 55.89 |
| Market Cap | $2.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 3.38 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.525 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 8.00% / 13920.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BETA]], [[JOBY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.23 | 62.44% | 4.19 | 0.8115 | 11.55% | -0.1642 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BETA]], [[JOBY]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $9.98 was 213% above ACHR's recorded price of $3.18 (9 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ACHR surged to 255% of volume, well above its 20-day avg of 30%
- **[medium] `options_pc_ratio_extreme`:** ACHR put/call volume ratio reached the 97th percentile of its 1-year range (0.81): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
