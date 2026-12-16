---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -53.98
quant_composite_score: 23.01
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
s5_d30: -22.23
s5_sv_pct: 35.63
s5_dtc: 3.83
s5_pc_vol: 1.344
s5_em_5d_pct: 11.55
s5_div: -0.187
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a7aa3b007ba19c715d192ddb2d24236064e3e82309dfc1ea8565c374957fdb80
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.98 / 23.01 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.378 / 0.891 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8749 / 1.0005 / 0.874 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 436 / 30 |
| 25d Skew Norm / 5d Delta | -0.0920 / -0.1367 |
| 25d Call Wing (Spread / OI) | 66.67% / 1627.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 2858.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.23 | 35.63% | 3.83 | 1.3443 | 11.55% | -0.1867 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[KTOS]], [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.42 was 95% above RDW's recorded price of $5.83 (12 analysts)
- **[medium] `price_sentiment_divergence`:** RDW price down 5.7% with significantly lower volume (0 vs 10.97M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.50) while the share price fell 7.6% on Dec 14
<!-- STAGE5_END -->
