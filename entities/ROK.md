---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 16.54
quant_composite_score: 58.27
market_cap: 42384535440.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.2
s5_sv_pct: 55.78
s5_dtc: 3.25
s5_pc_vol: 0.103
s5_em_5d_pct: 4.54
s5_div: 0.067
s5_wc_mat: 0.294
s5_updated: "2026-12-14"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: beefff260fe96c356d0a1688ae472318ca9850ba5ddf2b01197c4da79b973302
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.54 / 58.27 |
| Market Cap | $42.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 386.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.651 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3324 / 0.4339 / 0.766 |
| Primary 0.45d Spread / OI / DTE | 30.45% / 27 / 32 |
| 25d Skew Norm / 5d Delta | 0.1071 / -0.0961 |
| 25d Call Wing (Spread / OI) | 60.87% / 29.0 |
| 25d Put Wing (Spread / OI) | 67.83% / 81.0 |
| Risk Note |  | convexity_gate: spread 30.5%; OI 27 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.77%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14721 chars / No |
| Primary Risk | Revenue growth deceleration (-10pts YoY) and ARR headwinds contradict 'strong double-digit earnings growth' narrative; thin short wing amplifies gamma risk. |
| Tribunal Summary | Bull trap risk: Revenue growth deceleration and ARR disappointment signal demand softening. Management attributes delays to project timing, but organic growth drop is material. Thin short wing in 45D spread exacerbates downside risk if guidance is cut. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.2 | 55.78% | 3.25 | 0.1031 | 4.54% | 0.0671 | 0.294 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ROK 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** ROK sentiment reads bullish (0.14) while the share price fell 3.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ROK price down 3.7% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
