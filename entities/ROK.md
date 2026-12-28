---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 10.59
quant_composite_score: 55.29
market_cap: 44378856470.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.83
s5_sv_pct: 56.08
s5_dtc: 3.2
s5_pc_vol: 3.423
s5_em_5d_pct: 3.78
s5_div: 0.033
s5_wc_mat: 0.294
s5_updated: "2026-12-28"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c378fe59d9827734295c81e5dfeca43033a1e5a54955e0debece17d3dabf70a0
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.59 / 55.29 |
| Market Cap | $44.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 404.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.555 / 0.465 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3603 / 0.3194 / 1.128 |
| Primary 0.45d Spread / OI / DTE | 20.18% / 45 / 53 |
| 25d Skew Norm / 5d Delta | 0.2426 / 0.1007 |
| 25d Call Wing (Spread / OI) | 58.27% / 64.0 |
| 25d Put Wing (Spread / OI) | 31.47% / 53.0 |
| Risk Note |  | convexity_gate: spread 20.2%; OI 45 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.66%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14721 chars / No |
| Primary Risk | Revenue growth deceleration (-10pts YoY) and ARR headwinds contradict 'strong double-digit earnings growth' narrative; thin short wing amplifies gamma risk. |
| Tribunal Summary | Bull trap risk: Revenue growth deceleration and ARR disappointment signal demand softening. Management attributes delays to project timing, but organic growth drop is material. Thin short wing in 45D spread exacerbates downside risk if guidance is cut. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.83 | 56.08% | 3.2 | 3.4231 | 3.78% | 0.033 | 0.294 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** ROK shows unusual volume drop: 198.45K vs 962.39K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** ROK price up 2.5% with significantly lower volume (0 vs 1.00M average, 0.0x), weak move that may not be sustainable
- **[high] `options_pc_ratio_extreme`:** ROK put/call volume ratio reached the 99th percentile of its 1-year range (34.21): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
