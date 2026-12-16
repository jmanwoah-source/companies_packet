---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -42.73
quant_composite_score: 28.63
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
s5_d30: -6.41
s5_sv_pct: 55.83
s5_dtc: 7.51
s5_pc_vol: 0.203
s5_em_5d_pct: 11.27
s5_div: -0.08
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 4b7eda760ec7e1d9dc8b9c81e1b998d7146b0246f328bf08f3a9d310cefcb56a
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -42.73 / 28.63 |
| Market Cap | $1.85B (Sweet Spot $2B-$80B: No) |
| Price | 39.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.322 / 0.710 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7923 / 0.8607 / 0.920 |
| Primary 0.45d Spread / OI / DTE | 103.16% / 18 / 30 |
| 25d Skew Norm / 5d Delta | 0.2874 / 0.3494 |
| 25d Call Wing (Spread / OI) | 34.15% / 7.0 |
| 25d Put Wing (Spread / OI) | 138.03% / 4.0 |
| Risk Note |  | convexity_gate: spread 103.2%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.41 | 55.83% | 7.51 | 0.2031 | 11.27% | -0.0803 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TER]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 77% above COHU's recorded price of $38.24 (8 analysts)
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bullish (0.25) while the share price fell 6.4% on Dec 10
- **[medium] `price_sentiment_divergence`:** COHU price down 6.4% with lower than average volume (573.18K vs 881.27K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
