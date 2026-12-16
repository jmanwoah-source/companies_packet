---
ticker: DLR
name: "Digital Realty Trust, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -64.87
quant_composite_score: 17.57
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
s5_d30: -22.19
s5_sv_pct: 32.1
s5_dtc: 2.58
s5_pc_vol: 0.539
s5_em_5d_pct: 4.47
s5_div: -0.038
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b4a85d998aca713c7fd01d56659227ff196acad73a19e2fef02a2d4adda9eb16
---

# Digital Realty Trust, Inc. (DLR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.87 / 17.57 |
| Market Cap | $61.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.257 / 0.913 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3376 / 0.4179 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 21.82% / 315 / 30 |
| 25d Skew Norm / 5d Delta | 0.0628 / -0.0050 |
| 25d Call Wing (Spread / OI) | 47.37% / 597.0 |
| 25d Put Wing (Spread / OI) | 26.67% / 1737.0 |
| Risk Note |  | convexity_gate: spread 21.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.40%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EQIX]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.19 | 32.1% | 2.58 | 0.5389 | 4.47% | -0.0376 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.45 was 34% above DLR's recorded price of $164.79 (33 analysts)
- **[medium] `price_sentiment_divergence`:** DLR price up 2.4% with significantly lower volume (0 vs 2.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** DLR sentiment reads bullish (0.86) while the share price fell 1.1% on Dec 14
<!-- STAGE5_END -->
