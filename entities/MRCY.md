---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 45.16
quant_composite_score: 72.58
market_cap: 5550012420.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 55.45
s5_dtc: 10.9
s5_pc_vol: 1.483
s5_em_5d_pct: 7.15
s5_div: 0.425
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c575fe888740d5a60e3fb7803cedc826ee107940e797fe0c3f25fef5895eed83
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.16 / 72.58 |
| Market Cap | $5.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.764 / 0.351 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4591 / 0.5419 / 0.847 |
| Primary 0.45d Spread / OI / DTE | 68.80% / 55 / 29 |
| 25d Skew Norm / 5d Delta | -0.0701 / 0.0618 |
| 25d Call Wing (Spread / OI) | 128.21% / 15.0 |
| 25d Put Wing (Spread / OI) | 107.69% / 50.0 |
| Risk Note |  | convexity_gate: spread 68.8%; OI 55 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.82%), SHLD (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 55.45% | 10.9 | 1.4828 | 7.15% | 0.4252 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.3% with significantly lower volume (0 vs 511.01K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.0% with significantly lower volume (0 vs 519.18K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.4% with lower than average volume (376.05K vs 505.71K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
