---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.91
quant_composite_score: 84.45
market_cap: 5550012420.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.9
s5_sv_pct: 53.63
s5_dtc: 10.9
s5_pc_vol: 0.01
s5_em_5d_pct: 7.15
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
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
wiki_state_hash: c4274af11f32ef1da0a34960c42f53d34a377a1b797098efb452c7da4113fbdc
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.91 / 84.45 |
| Market Cap | $5.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.978 / 0.259 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5005 / 0.5922 / 0.845 |
| Primary 0.45d Spread / OI / DTE | 68.26% / 12 / 35 |
| 25d Skew Norm / 5d Delta | -0.1319 / N/A |
| 25d Call Wing (Spread / OI) | 196.04% / 47.0 |
| 25d Put Wing (Spread / OI) | 183.33% / 2.0 |
| Risk Note |  | convexity_gate: spread 68.3%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.82%), SHLD (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.9 | 53.63% | 10.9 | 0.01 | 7.15% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 4th percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 148% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** MRCY price up 3.5% with significantly lower volume (0 vs 527.43K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
