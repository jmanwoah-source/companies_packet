---
ticker: UMC
name: "United Microelectronics Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -74.01
quant_composite_score: 13.0
market_cap: 33374508836.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 48.21
s5_dtc: 2.64
s5_pc_vol: 0.118
s5_em_5d_pct: 7.22
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 0f5c924416110ec7bbe21f696b589fc0109819a52f89a7f9e85be2d9feb7b5b9
---

# United Microelectronics Corporation (UMC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.01 / 13.00 |
| Market Cap | $33.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.186 / 0.994 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5565 / 0.6172 / 0.902 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 7 / 57 |
| 25d Skew Norm / 5d Delta | 0.0800 / -0.1120 |
| 25d Call Wing (Spread / OI) | 33.33% / 384.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 1.0 |
| Risk Note |  | convexity_gate: spread 22.2%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[TSEM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 48.21% | 2.64 | 0.1185 | 7.22% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GFS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.87 was 31% above UMC's recorded price of $12.84 (5 analysts)
- **[medium] `short_interest_spike`:** Short interest in UMC rose 33% to 44.61M shares (~2.6 days to cover)
- **[medium] `price_sentiment_divergence`:** UMC price down 3.8% with significantly lower volume (0 vs 11.47M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
