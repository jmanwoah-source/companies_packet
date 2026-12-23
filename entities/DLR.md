---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -62.41
quant_composite_score: 18.79
market_cap: 65393629049.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 37.47
s5_dtc: 2.58
s5_pc_vol: 1.784
s5_em_5d_pct: 3.92
s5_div: 0.113
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0929a398f18b8137a8be2cf9e967afaa0475e7f08aaf9ba5b52df7f1268a10b0
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.41 / 18.79 |
| Market Cap | $65.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.198 / 0.820 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3000 / 0.3270 / 0.917 |
| Primary 0.45d Spread / OI / DTE | 31.03% / 20 / 58 |
| 25d Skew Norm / 5d Delta | 0.1187 / 0.0116 |
| 25d Call Wing (Spread / OI) | 32.48% / 9.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 11.0 |
| Risk Note |  | convexity_gate: spread 31.0%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 37.47% | 2.58 | 1.7842 | 3.92% | 0.1129 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bullish (0.50) while the share price fell 0.8% on Dec 22
- **[medium] `analyst_target_divergence`:** Analyst mean target $221.91 was 29% above DLR's recorded price of $171.11 (33 analysts)
- **[medium] `options_pc_ratio_extreme`:** DLR put/call volume ratio fell to the 4th percentile of its 1-year range (0.14): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
