---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 21.7
quant_composite_score: 60.85
market_cap: 817007550.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.88
s5_sv_pct: 59.0
s5_dtc: 3.44
s5_pc_vol: 0.457
s5_em_5d_pct: 15.33
s5_div: 0.362
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 941cae17f74aa3477e479a8f6a8f44ab6febb6582c40ec0e20bb831568ba05cb
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.70 / 60.85 |
| Market Cap | $817.0M (Sweet Spot $2B-$80B: No) |
| Price | 2.74 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.518 / 0.331 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9878 / 0.8795 / 1.123 |
| Primary 0.45d Spread / OI / DTE | 44.90% / 15 / 43 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 48.28% / 50.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 44.9%; OI 15 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.37%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.88 | 59.0% | 3.44 | 0.4571 | 15.33% | 0.3617 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[OKLO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $7.32 was 176% above SMR's recorded price of $2.65 (17 analysts)
- **[medium] `price_sentiment_divergence`:** SMR price down 2.6% with lower than average volume (17.11M vs 30.80M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SMR price down 2.2% with significantly lower volume (0 vs 31.31M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
