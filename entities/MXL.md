---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 9.58
quant_composite_score: 54.79
market_cap: 4299750000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.51
s5_sv_pct: 44.22
s5_dtc: 3.2
s5_pc_vol: 0.351
s5_em_5d_pct: 12.58
s5_div: 0.049
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 308f19c0f66dbbc23097dc98f0407695eaddda4d29602aff7687a55379191f42
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.58 / 54.79 |
| Market Cap | $4.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.563 / 0.481 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0103 / 0.9736 / 1.038 |
| Primary 0.45d Spread / OI / DTE | 37.21% / 12 / 50 |
| 25d Skew Norm / 5d Delta | 0.0201 / N/A |
| 25d Call Wing (Spread / OI) | 40.96% / 188.0 |
| 25d Put Wing (Spread / OI) | 24.00% / 31.0 |
| Risk Note |  | convexity_gate: spread 37.2%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.51 | 44.22% | 3.2 | 0.3507 | 12.58% | 0.0486 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]], [[MTSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.09 was 99% above MXL's recorded price of $44.65 (11 analysts)
- **[medium] `price_sentiment_divergence`:** MXL price down 2.8% with significantly lower volume (0 vs 1.45M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MXL price down 4.4% with significantly lower volume (689.49K vs 1.54M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
