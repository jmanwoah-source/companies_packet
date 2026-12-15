---
ticker: GFS
name: "GLOBALFOUNDRIES Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 3.61
quant_composite_score: 51.8
market_cap: 20254403101.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 37.34
s5_dtc: 2.22
s5_pc_vol: 0.064
s5_em_5d_pct: 8.04
s5_div: -0.0
s5_wc_mat: null
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 3ddc7604285f05a69c81bfbfddce7e6a263fe9715b1261775be390812dd61749
---

# GLOBALFOUNDRIES Inc. (GFS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 3.61 / 51.80 |
| Market Cap | $20.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.91 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.418 / 0.387 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 63.16% / 1168.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INTC]], [[TSEM]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 37.34% | 2.22 | 0.0641 | 8.04% | -0.0004 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]], [[UMC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.09 was 79% above GFS's recorded price of $35.77 (22 analysts)
- **[medium] `price_sentiment_divergence`:** GFS price down 3.1% with lower than average volume (2.50M vs 3.24M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** GFS sentiment reads bullish (0.43) while the share price fell 5.9% on Dec 10
<!-- STAGE5_END -->
