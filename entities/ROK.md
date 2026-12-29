---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -1.61
quant_composite_score: 49.19
market_cap: 44378856470.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.29
s5_sv_pct: 56.97
s5_dtc: 3.2
s5_pc_vol: 0.229
s5_em_5d_pct: 3.99
s5_div: 0.166
s5_wc_mat: 0.294
s5_updated: "2026-12-29"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8009d509e47fcb121c4fe98c50db63ff48604630da50d498da109a74c01daf5b
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.61 / 49.19 |
| Market Cap | $44.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 404.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.367 / 0.381 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3650 / 0.3091 / 1.181 |
| Primary 0.45d Spread / OI / DTE | 19.20% / 45 / 52 |
| 25d Skew Norm / 5d Delta | 0.1542 / 0.0309 |
| 25d Call Wing (Spread / OI) | 32.79% / 68.0 |
| 25d Put Wing (Spread / OI) | 42.22% / 53.0 |
| Risk Note |  | convexity_gate: spread 19.2%; OI 45 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.29 | 56.97% | 3.2 | 0.2292 | 3.99% | 0.1656 | 0.294 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** ROK shows unusual volume drop: 362.94K vs 958.74K average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** ROK shows unusual volume drop: 198.45K vs 962.39K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** ROK price up 2.5% with significantly lower volume (0 vs 1.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
