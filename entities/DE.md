---
ticker: DE
name: "Deere & Company"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -67.6
quant_composite_score: 16.2
market_cap: 172888167554.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.15
s5_sv_pct: 56.0
s5_dtc: 5.13
s5_pc_vol: 0.728
s5_em_5d_pct: 3.78
s5_div: -0.275
s5_wc_mat: 0.713
s5_updated: "2026-12-30"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 895823a2fe353a4660264a35a24c5c8cf82f6a13cf386d3cae3d8b461e76f916
---

# Deere & Company (DE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.60 / 16.20 |
| Market Cap | $172.89B (Sweet Spot $2B-$80B: No) |
| Price | 641.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.087 / 0.786 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3263 / 0.2667 / 1.224 |
| Primary 0.45d Spread / OI / DTE | 37.86% / 3 / 51 |
| 25d Skew Norm / 5d Delta | 0.1738 / 0.0947 |
| 25d Call Wing (Spread / OI) | 28.86% / 17.0 |
| 25d Put Wing (Spread / OI) | 41.73% / 320.0 |
| Risk Note |  | convexity_gate: spread 37.9%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.22%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.15 | 56.0% | 5.13 | 0.7277 | 3.78% | -0.2751 | 0.713 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** DE shows unusual volume drop: 257.85K vs 948.55K average (0.3x normal), indicating decreased interest or consolidation phase
- **[high] `sec_filing_risk_change`:** DE heavily rewrote the Risk Factors section in its new 10-K (filed 2026-12-17) vs the prior 10-K; change score 0.71 on a 0 to 1 scale
- **[medium] `price_sentiment_divergence`:** DE price down 2.2% with significantly lower volume (0 vs 1.23M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.713)
- [MODIFIED] Our financial results largely depend upon the agricultural market business cycle, as well as general economic conditions and outlook. Negative conditions in the agricultural industry and general econo
- [MODIFIED] ●The imposition of tariffs and retaliatory tariffs has impacted, and we expect will continue to impact, the sourcing of parts and components, the cost and profitability of manufacturing operations, an
<!-- STAGE5_END -->
