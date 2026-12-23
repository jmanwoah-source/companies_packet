---
ticker: UMC
name: "United Microelectronics Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -76.53
quant_composite_score: 11.73
market_cap: 33374508836.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.77
s5_sv_pct: 56.2
s5_dtc: 2.64
s5_pc_vol: 4.521
s5_em_5d_pct: 7.63
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: c11b66b7dcc69a423eeb26cebfe72e3b0fb4911457e64ad5c3a2611c25cd2d81
---

# United Microelectronics Corporation (UMC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.53 / 11.73 |
| Market Cap | $33.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 1.104 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5445 / 0.6629 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 37.04% / 26 / 58 |
| 25d Skew Norm / 5d Delta | 0.1139 / -0.0781 |
| 25d Call Wing (Spread / OI) | 50.00% / 324.0 |
| 25d Put Wing (Spread / OI) | 105.88% / 0.0 |
| Risk Note |  | convexity_gate: spread 37.0%; OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.77 | 56.2% | 2.64 | 4.5206 | 7.63% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GFS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.87 was 32% above UMC's recorded price of $12.76 (5 analysts)
- **[medium] `short_interest_spike`:** Short interest in UMC rose 33% to 44.61M shares (~2.6 days to cover)
- **[medium] `price_sentiment_divergence`:** UMC price down 3.8% with significantly lower volume (0 vs 11.47M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
