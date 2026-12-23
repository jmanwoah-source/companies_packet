---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -56.04
quant_composite_score: 21.98
market_cap: 1666458540.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.28
s5_sv_pct: 40.97
s5_dtc: 3.83
s5_pc_vol: 0.544
s5_em_5d_pct: 11.13
s5_div: 0.07
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 14f19d487816c6f200eae8dac06e3f8b38c9d8b48ce8db6fa4f2396c83f9b05e
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.04 / 21.98 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.367 / 0.906 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7775 / 0.8867 / 0.877 |
| Primary 0.45d Spread / OI / DTE | 47.62% / 3437 / 58 |
| 25d Skew Norm / 5d Delta | -0.0538 / -0.1694 |
| 25d Call Wing (Spread / OI) | 15.38% / 1141.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 369.0 |
| Risk Note |  | convexity_gate: spread 47.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.28 | 40.97% | 3.83 | 0.5437 | 11.13% | 0.07 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.33 was 77% above RDW's recorded price of $6.38 (12 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.20) while the share price fell 6.5% on Dec 22
- **[medium] `price_sentiment_divergence`:** RDW price down 6.5% with significantly lower volume (0 vs 11.69M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
