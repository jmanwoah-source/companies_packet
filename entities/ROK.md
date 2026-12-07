---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: EMERGING_EDGE
net_score: 52.68
quant_composite_score: 76.34
market_cap: 44191168580.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.55
s5_sv_pct: 68.55
s5_dtc: 2.4
s5_pc_vol: 1.579
s5_em_5d_pct: 4.19
s5_div: -0.167
s5_wc_mat: 0.294
s5_updated: "2026-12-07"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 734f9651d4dec964a133e3f7a7658e437c3eee5d40b710610768e1cef9e8a3cd
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 52.68 / 76.34 |
| Market Cap | $44.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 402.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.936 / 0.438 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3173 / 0.4408 / 0.720 |
| Primary 0.45d Spread / OI / DTE | 26.09% / 31 / 39 |
| 25d Skew Norm / 5d Delta | 0.0161 / -0.0702 |
| 25d Call Wing (Spread / OI) | 45.67% / 28.0 |
| 25d Put Wing (Spread / OI) | 28.97% / 67.0 |
| Risk Note |  | convexity_gate: spread 26.1%; OI 31 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.76%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14721 chars / No |
| Primary Risk | Revenue growth deceleration (-10pts YoY) and ARR headwinds contradict 'strong double-digit earnings growth' narrative; thin short wing amplifies gamma risk. |
| Tribunal Summary | Bull trap risk: Revenue growth deceleration and ARR disappointment signal demand softening. Management attributes delays to project timing, but organic growth drop is material. Thin short wing in 45D spread exacerbates downside risk if guidance is cut. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.55 | 68.55% | 2.4 | 1.5789 | 4.19% | -0.1667 | 0.294 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** ROK price up 2.4% with lower than average volume (520.70K vs 1.04M average, 0.5x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** ROK 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `company_kpi_trend`:** ROK: Organic Revenue Growth down 10.0 points year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)
<!-- STAGE5_END -->
