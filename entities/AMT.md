---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -28.21
quant_composite_score: 35.9
market_cap: 91945850640.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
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
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: caa016e8b06534cd402618128b702ab1ef9c7f41090cb78d6bcea92def2a179c
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.21 / 35.90 |
| Market Cap | $91.95B (Sweet Spot $2B-$80B: No) |
| Price | 198.26 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.395 / 0.642 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2265 / 0.2213 / 1.024 |
| Primary 0.45d Spread / OI / DTE | 6.54% / 419 / 59 |
| 25d Skew Norm / 5d Delta | 0.1413 / 0.0314 |
| 25d Call Wing (Spread / OI) | 28.57% / 762.0 |
| 25d Put Wing (Spread / OI) | 25.35% / 12.0 |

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
