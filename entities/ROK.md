---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 17.3
quant_composite_score: 58.65
market_cap: 43715912110.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.1
s5_sv_pct: 59.36
s5_dtc: 3.25
s5_pc_vol: 0.291
s5_em_5d_pct: 3.92
s5_div: -0.011
s5_wc_mat: 0.294
s5_updated: "2026-12-24"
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
wiki_state_hash: 44ade8e2bd6ab5617f8ce5c9bc50d9014be32bf4e1b5a39ad3840c438a026079
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.30 / 58.65 |
| Market Cap | $43.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 398.29 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.533 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3594 / 0.3200 / 1.123 |
| Primary 0.45d Spread / OI / DTE | 14.84% / 45 / 57 |
| 25d Skew Norm / 5d Delta | 0.1233 / -0.0138 |
| 25d Call Wing (Spread / OI) | 18.92% / 63.0 |
| 25d Put Wing (Spread / OI) | 27.41% / 53.0 |
| Risk Note |  | convexity_gate: OI 45 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.72%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14721 chars / No |
| Primary Risk | Revenue growth deceleration (-10pts YoY) and ARR headwinds contradict 'strong double-digit earnings growth' narrative; thin short wing amplifies gamma risk. |
| Tribunal Summary | Bull trap risk: Revenue growth deceleration and ARR disappointment signal demand softening. Management attributes delays to project timing, but organic growth drop is material. Thin short wing in 45D spread exacerbates downside risk if guidance is cut. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.1 | 59.36% | 3.25 | 0.2908 | 3.92% | -0.0107 | 0.294 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** ROK price up 2.5% with significantly lower volume (0 vs 1.00M average, 0.0x), weak move that may not be sustainable
- **[high] `options_pc_ratio_extreme`:** ROK put/call volume ratio reached the 99th percentile of its 1-year range (34.21): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ROK price up 2.6% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
