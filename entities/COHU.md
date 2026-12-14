---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -29.52
quant_composite_score: 35.24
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
s5_d30: -4.01
s5_sv_pct: 20.01
s5_dtc: 7.51
s5_pc_vol: 0.381
s5_em_5d_pct: 11.55
s5_div: 0.146
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: dcd51d66f962f7dd140fd2d00f927fe15bd1a109bdc8c3d7a5591ec3710ecfe8
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -29.52 / 35.24 |
| Market Cap | $1.85B (Sweet Spot $2B-$80B: No) |
| Price | 39.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.350 / 0.609 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8721 / 0.9111 / 0.957 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 2 / 32 |
| 25d Skew Norm / 5d Delta | 0.0095 / -0.0428 |
| 25d Call Wing (Spread / OI) | 130.16% / 18.0 |
| 25d Put Wing (Spread / OI) | 100.00% / 3.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 20.01% | 7.51 | 0.381 | 11.55% | 0.146 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 73% above COHU's recorded price of $39.16 (8 analysts)
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bullish (0.25) while the share price fell 6.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** COHU price down 6.4% with lower than average volume (573.18K vs 881.27K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
