---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -57.32
quant_composite_score: 21.34
market_cap: 61534705033.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.65
s5_sv_pct: 32.3
s5_dtc: 2.58
s5_pc_vol: 0.081
s5_em_5d_pct: 4.47
s5_div: -0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9fe8ced10a34548223d342d060cfbc12c8d5e9ec37251de7b454aa69fa55d7b1
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.32 / 21.34 |
| Market Cap | $61.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.913 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3358 / 0.3934 / 0.854 |
| Primary 0.45d Spread / OI / DTE | 23.26% / 326 / 31 |
| 25d Skew Norm / 5d Delta | 0.0128 / -0.1455 |
| 25d Call Wing (Spread / OI) | 37.04% / 254.0 |
| 25d Put Wing (Spread / OI) | 36.73% / 430.0 |
| Risk Note |  | convexity_gate: spread 23.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.65 | 32.3% | 2.58 | 0.0809 | 4.47% | -0.0421 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.45 was 38% above DLR's recorded price of $160.88 (33 analysts)
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bullish (0.94) while the share price fell 1.1% on Dec 14
- **[medium] `options_pc_ratio_extreme`:** DLR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.08): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
