---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 10.65
quant_composite_score: 55.33
market_cap: 42384535440.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.26
s5_sv_pct: 27.68
s5_dtc: 3.25
s5_pc_vol: 2.205
s5_em_5d_pct: 4.47
s5_div: 0.075
s5_wc_mat: 0.294
s5_updated: "2026-12-15"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e3c9c785c752555b66a175d8dec501429b4e7d009cd2666900629c75ae6f54ec
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.65 / 55.33 |
| Market Cap | $42.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 386.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.600 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3283 / 0.4346 / 0.755 |
| Primary 0.45d Spread / OI / DTE | 12.56% / 37 / 31 |
| 25d Skew Norm / 5d Delta | 0.1087 / 0.0069 |
| 25d Call Wing (Spread / OI) | 43.48% / 165.0 |
| 25d Put Wing (Spread / OI) | 45.26% / 91.0 |
| Risk Note |  | convexity_gate: OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.26 | 27.68% | 3.25 | 2.205 | 4.47% | 0.0752 | 0.294 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[EMR]], [[HON]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ROK 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** ROK sentiment reads bullish (0.14) while the share price fell 3.7% on Dec 10
- **[medium] `price_sentiment_divergence`:** ROK price down 3.7% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
