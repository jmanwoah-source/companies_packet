---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -22.43
quant_composite_score: 38.79
market_cap: 91945850640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.1
s5_sv_pct: 54.1
s5_dtc: 2.4
s5_pc_vol: 0.325
s5_em_5d_pct: 3.58
s5_div: 0.267
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 81d398b2d248d12c1f741a2116687874c941bb3d7aa9b20268e94359a0d21765
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.43 / 38.79 |
| Market Cap | $91.95B (Sweet Spot $2B-$80B: No) |
| Price | 198.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.395 / 0.589 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2500 / 0.2260 / 1.106 |
| Primary 0.45d Spread / OI / DTE | 33.77% / 377 / 60 |
| 25d Skew Norm / 5d Delta | 0.1164 / 0.0065 |
| 25d Call Wing (Spread / OI) | 16.39% / 651.0 |
| 25d Put Wing (Spread / OI) | 30.30% / 17.0 |
| Risk Note |  | convexity_gate: spread 33.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (15.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.1 | 54.1% | 2.4 | 0.3247 | 3.58% | 0.2667 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CCI]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 4th percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** AMT price up 2.1% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** AMT 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
