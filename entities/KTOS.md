---
ticker: KTOS
name: "Kratos Defense & Security Solutions, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 16.83
quant_composite_score: 58.42
market_cap: 5815768662.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.38
s5_sv_pct: 40.7
s5_dtc: 1.69
s5_pc_vol: 0.425
s5_em_5d_pct: 10.38
s5_div: 0.247
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 659e7ef34f5b31d3324735ea71117c5b335e2a6ed788eb96194bc8ddc2b005a4
---

# Kratos Defense & Security Solutions, Inc. (KTOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.83 / 58.42 |
| Market Cap | $5.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.89 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.569 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6544 / 0.6764 / 0.967 |
| Primary 0.45d Spread / OI / DTE | 33.33% / 852 / 38 |
| 25d Skew Norm / 5d Delta | 0.0711 / 0.1088 |
| 25d Call Wing (Spread / OI) | 31.58% / 1381.0 |
| 25d Put Wing (Spread / OI) | 116.67% / 235.0 |
| Risk Note |  | convexity_gate: spread 33.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.73%), SHLD (1.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[MRCY]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.38 | 40.7% | 1.69 | 0.4249 | 10.38% | 0.2474 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRCY]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $71.08 was 139% above KTOS's recorded price of $29.66 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KTOS surged to 140% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** KTOS price down 4.0% with lower than average volume (2.47M vs 4.03M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
