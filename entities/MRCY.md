---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 62.64
quant_composite_score: 81.32
market_cap: 5283782406.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.41
s5_sv_pct: 51.46
s5_dtc: 10.9
s5_pc_vol: 1.219
s5_em_5d_pct: 7.36
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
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
wiki_state_hash: ad9f3737c13f35412fdb5268be5e5cf4b71f1fa98e71f1dc54a7c5e21a38a7c1
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.64 / 81.32 |
| Market Cap | $5.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 86.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.842 / 0.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4713 / 0.6212 / 0.759 |
| Primary 0.45d Spread / OI / DTE | 91.82% / 12 / 36 |
| 25d Skew Norm / 5d Delta | 0.1250 / N/A |
| 25d Call Wing (Spread / OI) | 101.54% / 47.0 |
| 25d Put Wing (Spread / OI) | 152.94% / 2.0 |
| Risk Note |  | convexity_gate: spread 91.8%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.66%), SHLD (0.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.41 | 51.46% | 10.9 | 1.2188 | 7.36% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 148% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** MRCY price up 3.5% with significantly lower volume (0 vs 527.43K average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MRCY surged to 217% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
