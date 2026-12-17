---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -80.96
quant_composite_score: 9.52
market_cap: 61534705033.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -21.34
s5_sv_pct: 43.13
s5_dtc: 2.58
s5_pc_vol: 1.039
s5_em_5d_pct: 4.4
s5_div: 0.089
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0f86d97837141ef66cb85e3ae13151cc955978286609c2d8a8e79b099f933982
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.96 / 9.52 |
| Market Cap | $61.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.171 / 1.128 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3008 / 0.4237 / 0.710 |
| Primary 0.45d Spread / OI / DTE | 23.73% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1646 / 0.0968 |
| 25d Call Wing (Spread / OI) | 52.63% / 1709.0 |
| 25d Put Wing (Spread / OI) | 34.48% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -21.34 | 43.13% | 2.58 | 1.0391 | 4.4% | 0.0892 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.45 was 32% above DLR's recorded price of $167.77 (33 analysts)
- **[medium] `price_sentiment_divergence`:** DLR price up 2.4% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bullish (0.86) while the share price fell 1.1% on Dec 14
<!-- STAGE5_END -->
