---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -67.25
quant_composite_score: 16.37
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
s5_d30: -15.56
s5_sv_pct: 36.83
s5_dtc: 3.83
s5_pc_vol: 1.816
s5_em_5d_pct: 11.82
s5_div: 0.379
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: dda3e50f308b647afe8261eb6c1999eae60e74d958d962473958cbc628c58d5c
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.25 / 16.37 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.295 / 0.989 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7989 / 1.0018 / 0.797 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 21 / 43 |
| 25d Skew Norm / 5d Delta | -0.0330 / -0.0777 |
| 25d Call Wing (Spread / OI) | 100.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 27.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.56 | 36.83% | 3.83 | 1.8161 | 11.82% | 0.3792 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.42 was 104% above RDW's recorded price of $5.59 (12 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.33) while the share price fell 4.1% on Dec 16
- **[medium] `price_sentiment_divergence`:** RDW price down 4.1% with significantly lower volume (0 vs 10.85M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
