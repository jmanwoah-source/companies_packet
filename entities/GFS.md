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
s5_d30: -4.01
s5_sv_pct: 36.89
s5_dtc: 2.22
s5_pc_vol: 0.478
s5_em_5d_pct: 7.84
s5_div: -0.022
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 02e8f8056524f1dfbeda65d1c8d41cd69f80ee5d4231f2caa7561c470a810488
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
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 31.58% / 1130.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INTC]], [[TSEM]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 36.89% | 2.22 | 0.4781 | 7.84% | -0.0219 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.32 was 74% above GFS's recorded price of $36.91 (22 analysts)
- **[medium] `sentiment_price_divergence`:** GFS sentiment reads bullish (0.43) while the share price fell 5.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** GFS price down 5.9% with lower than average volume (2.22M vs 3.66M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
