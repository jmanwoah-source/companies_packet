---
ticker: MRCY
name: "Mercury Systems, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 63.69
quant_composite_score: 81.85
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
s5_d30: -18.46
s5_sv_pct: 53.59
s5_dtc: 10.9
s5_pc_vol: 0.535
s5_em_5d_pct: 7.08
s5_div: 0.035
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: 4a19d13d6d284546a4369d2a0c0bbe820113ffdd626adfcb89ce48456b608812
---

# Mercury Systems, Inc. (MRCY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.69 / 81.85 |
| Market Cap | $5.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.865 / 0.225 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5262 / 0.5510 / 0.955 |
| Primary 0.45d Spread / OI / DTE | 69.82% / 54 / 31 |
| 25d Skew Norm / 5d Delta | -0.0730 / -0.1980 |
| 25d Call Wing (Spread / OI) | 194.03% / 36.0 |
| 25d Put Wing (Spread / OI) | 171.43% / 50.0 |
| Risk Note |  | convexity_gate: spread 69.8%; OI 54 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.82%), SHLD (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KRMN]], [[KTOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 53.59% | 10.9 | 0.5349 | 7.08% | 0.035 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** MRCY price down 2.4% with lower than average volume (376.05K vs 505.71K average, 0.7x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** MRCY put/call volume ratio fell to the 2nd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
