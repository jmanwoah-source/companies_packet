---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 10.73
quant_composite_score: 55.36
market_cap: 46334080000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.09
s5_sv_pct: 65.93
s5_dtc: 4.24
s5_pc_vol: 2.07
s5_em_5d_pct: 5.16
s5_div: -0.13
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3a8804a8146425b06603781cb5b30d92eec59795da4992329c1b2b0a4c02727d
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.73 / 55.36 |
| Market Cap | $46.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.527 / 0.435 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3618 / 0.3628 / 0.997 |
| Primary 0.45d Spread / OI / DTE | 22.42% / 25 / 58 |
| 25d Skew Norm / 5d Delta | 0.0746 / 0.0081 |
| 25d Call Wing (Spread / OI) | 21.74% / 7.0 |
| 25d Put Wing (Spread / OI) | 18.80% / 503.0 |
| Risk Note |  | convexity_gate: spread 22.4%; OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.09 | 65.93% | 4.24 | 2.07 | 5.16% | -0.1295 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 39% above ADSK's recorded price of $220.12 (34 analysts)
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.17) while the share price fell 3.0% on Dec 21
- **[medium] `price_sentiment_divergence`:** ADSK price down 3.0% with significantly lower volume (0 vs 2.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
