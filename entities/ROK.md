---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -19.1
quant_composite_score: 40.45
market_cap: 42384535440.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -64.88
s5_sv_pct: 49.48
s5_dtc: 3.25
s5_pc_vol: 34.209
s5_em_5d_pct: 4.61
s5_div: 0.063
s5_wc_mat: 0.294
s5_updated: "2026-12-17"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0824ffaf77952dab1d1df74ab68a1358f171236b15980cc125c942ee02335783
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.10 / 40.45 |
| Market Cap | $42.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 386.16 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.490 / 0.654 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2809 / 0.4320 / 0.650 |
| Primary 0.45d Spread / OI / DTE | 33.73% / 165 / 29 |
| 25d Skew Norm / 5d Delta | 0.2136 / 0.0206 |
| 25d Call Wing (Spread / OI) | 65.17% / 34.0 |
| 25d Put Wing (Spread / OI) | 56.14% / 68.0 |
| Risk Note |  | convexity_gate: spread 33.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -64.88 | 49.48% | 3.25 | 34.209 | 4.61% | 0.0634 | 0.294 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[EMR]]

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** ROK put/call volume ratio reached the 99th percentile of its 1-year range (34.21): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ROK price up 2.6% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ROK price down 3.2% with significantly lower volume (0 vs 1.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
