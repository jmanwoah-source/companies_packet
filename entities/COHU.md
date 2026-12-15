---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -32.91
quant_composite_score: 33.55
market_cap: 1854166124.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.08
s5_sv_pct: 42.64
s5_dtc: 7.51
s5_pc_vol: 0.029
s5_em_5d_pct: 12.16
s5_div: -0.035
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 09b83b6d8338a2e47240860cf5862ad9080cedc00e6dc9e33678200c794bcce9
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -32.91 / 33.55 |
| Market Cap | $1.85B (Sweet Spot $2B-$80B: No) |
| Price | 39.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.318 / 0.609 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8453 / 0.9073 / 0.932 |
| Primary 0.45d Spread / OI / DTE | 81.97% / 2 / 31 |
| 25d Skew Norm / 5d Delta | 0.0401 / 0.0127 |
| 25d Call Wing (Spread / OI) | 45.61% / 18.0 |
| 25d Put Wing (Spread / OI) | 82.35% / 3.0 |
| Risk Note |  | convexity_gate: spread 82.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.08 | 42.64% | 7.51 | 0.0289 | 12.16% | -0.0352 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]], [[KLIC]], [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 76% above COHU's recorded price of $38.49 (8 analysts)
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bullish (0.25) while the share price fell 6.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** COHU price down 6.4% with lower than average volume (573.18K vs 881.27K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
