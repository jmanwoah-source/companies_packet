---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.72
quant_composite_score: 25.14
market_cap: 2098957719.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 58.67
s5_dtc: 7.51
s5_pc_vol: 0.415
s5_em_5d_pct: 11.89
s5_div: 0.423
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: bf51a5aba514fb5979544bebfb6f630763b74a848d8d094715174c8cdf4beb40
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.72 / 25.14 |
| Market Cap | $2.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.255 / 0.719 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8254 / 0.9118 / 0.905 |
| Primary 0.45d Spread / OI / DTE | 68.49% / 2 / 35 |
| 25d Skew Norm / 5d Delta | -0.0620 / N/A |
| 25d Call Wing (Spread / OI) | 155.56% / 7.0 |
| 25d Put Wing (Spread / OI) | 52.63% / 3.0 |
| Risk Note |  | convexity_gate: spread 68.5%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 58.67% | 7.51 | 0.4146 | 11.89% | 0.4233 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]], [[KLIC]], [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 74% above COHU's recorded price of $38.88 (8 analysts)
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bullish (0.25) while the share price fell 6.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** COHU price down 6.4% with lower than average volume (573.18K vs 881.27K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
