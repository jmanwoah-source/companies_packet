---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -42.64
quant_composite_score: 28.68
market_cap: 39097466457.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 59.34
s5_dtc: 4.19
s5_pc_vol: 0.982
s5_em_5d_pct: 3.58
s5_div: 0.525
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: aea5d79aee21d45636ac9df7de3178ed3efbc39568e155b22000101da2ac8fdd
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -42.64 / 28.68 |
| Market Cap | $39.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 91.89 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.238 / 0.625 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3034 / 0.2310 / 1.314 |
| Primary 0.45d Spread / OI / DTE | 17.65% / 33 / 50 |
| 25d Skew Norm / 5d Delta | 0.0227 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 80.0 |
| 25d Put Wing (Spread / OI) | 34.48% / 56.0 |
| Risk Note |  | convexity_gate: OI 33 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (11.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 59.34% | 4.19 | 0.9816 | 3.58% | 0.525 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SBAC]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** CCI price down 2.0% with lower than average volume (1.91M vs 2.84M average, 0.7x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** CCI shows unusual volume drop: 1.04M vs 3.01M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
