---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 44.69
quant_composite_score: 72.35
market_cap: 5320335726.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 29.94
s5_dtc: 10.9
s5_pc_vol: 0.639
s5_em_5d_pct: 6.74
s5_div: 0.3
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: 1bab8db0669e7162dae800504f96d4fd119ffe88aa3e95923aae190bf5abf0d5
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.69 / 72.35 |
| Market Cap | $5.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 87.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.698 / 0.289 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5498 / 0.4964 / 1.108 |
| Primary 0.45d Spread / OI / DTE | 58.82% / 1 / 59 |
| 25d Skew Norm / 5d Delta | 0.0977 / 0.1678 |
| 25d Call Wing (Spread / OI) | 71.84% / 0.0 |
| 25d Put Wing (Spread / OI) | 45.71% / 213.0 |
| Risk Note |  | convexity_gate: spread 58.8%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.74%), SHLD (0.90%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 29.94% | 10.9 | 0.6389 | 6.74% | 0.3004 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]], [[KTOS]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.3% with significantly lower volume (0 vs 511.01K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.0% with significantly lower volume (0 vs 519.18K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.4% with lower than average volume (376.05K vs 505.71K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
