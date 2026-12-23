---
ticker: STM
name: "STMicroelectronics N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -71.82
quant_composite_score: 14.09
market_cap: 41992347003.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.52
s5_sv_pct: 36.08
s5_dtc: 1.0
s5_pc_vol: 0.46
s5_em_5d_pct: 6.74
s5_div: -0.14
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 2e5c5b88a5c101c861d6fdfd8d7aa7db028449767b476ded0d306acd30a83370
---

# STMicroelectronics N.V. (STM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.82 / 14.09 |
| Market Cap | $41.99B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.07 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.140 / 0.908 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 58 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 45.45% / 58.0 |
| 25d Put Wing (Spread / OI) | 33.33% / 277.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (1.03%), QTUM (0.88%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[NXPI]], [[ON]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.52 | 36.08% | 1.0 | 0.4602 | 6.74% | -0.1397 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.27 was 48% above STM's recorded price of $45.31 (13 analysts)
- **[medium] `price_sentiment_divergence`:** STM price down 3.8% with significantly lower volume (0 vs 8.80M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** STM price up 6.0% with significantly lower volume (0 vs 8.79M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
