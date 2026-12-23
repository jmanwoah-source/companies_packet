---
ticker: COHU
name: "Cohu, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -47.49
quant_composite_score: 26.26
market_cap: 2029355467.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.9
s5_sv_pct: 42.53
s5_dtc: 7.51
s5_pc_vol: 0.917
s5_em_5d_pct: 10.86
s5_div: 0.236
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 645f93cbde582bec3ef9b34363773afb82e1baf5651a2493349e424aa4024a24
---

# Cohu, Inc. (COHU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.49 / 26.26 |
| Market Cap | $2.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.306 / 0.745 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7365 / 0.7725 / 0.953 |
| Primary 0.45d Spread / OI / DTE | 115.97% / 13 / 58 |
| 25d Skew Norm / 5d Delta | 0.1635 / 0.1114 |
| 25d Call Wing (Spread / OI) | 157.89% / 47.0 |
| 25d Put Wing (Spread / OI) | 109.24% / 23.0 |
| Risk Note |  | convexity_gate: spread 116.0%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AEHR]], [[FORM]], [[KLIC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.9 | 42.53% | 7.51 | 0.9167 | 10.86% | 0.236 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FORM]], [[KLIC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.88 was 71% above COHU's recorded price of $39.53 (8 analysts)
- **[medium] `price_sentiment_divergence`:** COHU price down 6.5% with lower than average volume (538.22K vs 735.75K average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** COHU sentiment reads bearish (-0.50) while the share price rose 6.0% on Dec 17
<!-- STAGE5_END -->
