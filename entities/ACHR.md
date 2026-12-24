---
ticker: ACHR
name: "Archer Aviation Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 33.63
quant_composite_score: 66.81
market_cap: 2785456080.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.83
s5_sv_pct: 50.11
s5_dtc: 3.93
s5_pc_vol: 1.113
s5_em_5d_pct: 11.41
s5_div: 0.014
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2880affb1e31cc51c7cc3332e6762fd904decf23ec098148d7ba802a901af834
---

# Archer Aviation Inc. (ACHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.63 / 66.81 |
| Market Cap | $2.79B (Sweet Spot $2B-$80B: Yes) |
| Price | 2.97 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.597 / 0.299 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 1574.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.39%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BETA]], [[JOBY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.83 | 50.11% | 3.93 | 1.1135 | 11.41% | 0.0143 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BETA]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $9.98 was 240% above ACHR's recorded price of $2.93 (9 analysts)
- **[high] `options_pc_ratio_extreme`:** ACHR put/call volume ratio reached the 99th percentile of its 1-year range (1.11): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ACHR sentiment reads bullish (0.17) while the share price fell 3.3% on Dec 22
<!-- STAGE5_END -->
