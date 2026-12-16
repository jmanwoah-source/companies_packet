---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 60.06
quant_composite_score: 80.03
market_cap: 5550012420.0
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
s5_sv_pct: 40.55
s5_dtc: 10.9
s5_pc_vol: 0.1
s5_em_5d_pct: 7.01
s5_div: 0.066
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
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
wiki_state_hash: d5302cb2e94c2feba2de0b8a07a6277c9a823afb07ea4674c47911ae394638bb
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.06 / 80.03 |
| Market Cap | $5.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.815 / 0.225 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5341 / 0.5323 / 1.003 |
| Primary 0.45d Spread / OI / DTE | 55.81% / 18 / 30 |
| 25d Skew Norm / 5d Delta | -0.1183 / 0.0136 |
| 25d Call Wing (Spread / OI) | 178.49% / 17.0 |
| 25d Put Wing (Spread / OI) | 100.00% / 2.0 |
| Risk Note |  | convexity_gate: spread 55.8%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.82%), SHLD (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 40.55% | 10.9 | 0.1 | 7.01% | 0.0658 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.0% with significantly lower volume (0 vs 519.18K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.4% with lower than average volume (376.05K vs 505.71K average, 0.7x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
