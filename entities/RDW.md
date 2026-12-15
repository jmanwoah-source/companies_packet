---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -66.32
quant_composite_score: 16.84
market_cap: 1673965110.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.35
s5_sv_pct: 44.32
s5_dtc: 3.83
s5_pc_vol: 0.376
s5_em_5d_pct: 11.82
s5_div: -0.303
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 57df13a9d11dfd5c47826c6a5120eb4b283189bf8f42d7f0d58ef1511480aacc
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.32 / 16.84 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.270 / 0.949 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7928 / 1.0285 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 393 / 31 |
| 25d Skew Norm / 5d Delta | 0.1372 / 0.1083 |
| 25d Call Wing (Spread / OI) | 85.71% / 1539.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 2868.0 |
| Risk Note |  | convexity_gate: spread 31.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.35 | 44.32% | 3.83 | 0.3755 | 11.82% | -0.3033 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.42 was 84% above RDW's recorded price of $6.18 (12 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.50) while the share price fell 7.6% on Dec 14
- **[medium] `options_skew_extreme`:** RDW 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
