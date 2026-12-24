---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 12.25
quant_composite_score: 56.12
market_cap: 46334080000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.05
s5_sv_pct: 61.0
s5_dtc: 4.24
s5_pc_vol: 3.737
s5_em_5d_pct: 5.09
s5_div: -0.124
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8a9dc8d692ebd4da70fd4959552ebd45e02fc84d32a7fd6c6d8816e4d07076a2
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.25 / 56.12 |
| Market Cap | $46.33B (Sweet Spot $2B-$80B: Yes) |
| Price | 222.76 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.556 / 0.451 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3718 / 0.3638 / 1.022 |
| Primary 0.45d Spread / OI / DTE | 11.36% / 49 / 57 |
| 25d Skew Norm / 5d Delta | -0.0148 / -0.0813 |
| 25d Call Wing (Spread / OI) | 61.90% / 2.0 |
| 25d Put Wing (Spread / OI) | 15.69% / 504.0 |
| Risk Note |  | convexity_gate: OI 49 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.05 | 61.0% | 4.24 | 3.7371 | 5.09% | -0.1236 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 42% above ADSK's recorded price of $215.80 (34 analysts)
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
- **[medium] `options_pc_ratio_extreme`:** ADSK put/call volume ratio reached the 96th percentile of its 1-year range (3.74): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
