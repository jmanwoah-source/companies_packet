---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -77.8
quant_composite_score: 11.1
market_cap: 123891623620.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -27.81
s5_sv_pct: 46.5
s5_dtc: 2.82
s5_pc_vol: 2.29
s5_em_5d_pct: 4.4
s5_div: -0.285
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: eba70ea2154afe3a6e1b4a7d9f92087c6963cb5b5c66832108040a0ebe716981
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.80 / 11.10 |
| Market Cap | $123.89B (Sweet Spot $2B-$80B: No) |
| Price | 156.34 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.140 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3485 / 0.3327 / 1.048 |
| Primary 0.45d Spread / OI / DTE | 6.49% / 3956 / 58 |
| 25d Skew Norm / 5d Delta | 0.0864 / 0.0337 |
| 25d Call Wing (Spread / OI) | 9.42% / 5254.0 |
| 25d Put Wing (Spread / OI) | 7.14% / 2232.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -27.81 | 46.5% | 2.82 | 2.2902 | 4.4% | -0.2854 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $229.75 was 42% above BA's recorded price of $161.02 (28 analysts)
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 96th percentile of its 1-year range (2.29): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** BA price up 3.1% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
