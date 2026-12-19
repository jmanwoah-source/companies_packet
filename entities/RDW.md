---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -71.84
quant_composite_score: 14.08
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
s5_d30: -53.04
s5_sv_pct: 42.15
s5_dtc: 3.83
s5_pc_vol: 0.094
s5_em_5d_pct: 11.07
s5_div: 0.268
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0b5f6bef1b289089f2503d26f6d4dc0dabac072d023ab7a49fab916f9434fdac
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.84 / 14.08 |
| Market Cap | $1.67B (Sweet Spot $2B-$80B: No) |
| Price | 6.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.214 / 0.983 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8210 / 1.0605 / 0.774 |
| Primary 0.45d Spread / OI / DTE | 33.33% / 135 / 42 |
| 25d Skew Norm / 5d Delta | 0.1156 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 27.0 |
| Risk Note |  | convexity_gate: spread 33.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (6.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -53.04 | 42.15% | 3.83 | 0.0939 | 11.07% | 0.2678 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]], [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.42 was 86% above RDW's recorded price of $6.11 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** RDW put/call volume ratio fell to the 2nd percentile of its 1-year range (0.09): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** RDW price up 9.3% with significantly lower volume (0 vs 10.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
