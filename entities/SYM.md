---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 67.84
quant_composite_score: 83.92
market_cap: 23958740545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 48.66
s5_dtc: 11.47
s5_pc_vol: 3.475
s5_em_5d_pct: 8.66
s5_div: -0.222
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b227d51fd955bc7c514799705d12bab04ca934ccf755764450499f175e384084
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.84 / 83.92 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.823 / 0.121 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6608 / 0.7167 / 0.922 |
| Primary 0.45d Spread / OI / DTE | 47.27% / 150 / 38 |
| 25d Skew Norm / 5d Delta | 0.0999 / 0.2367 |
| 25d Call Wing (Spread / OI) | 105.26% / 351.0 |
| 25d Put Wing (Spread / OI) | 27.45% / 226.0 |
| Risk Note |  | convexity_gate: spread 47.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -15, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.56%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 48.66% | 11.47 | 3.4751 | 8.66% | -0.2222 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.59 was 53% above SYM's recorded price of $36.95 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SYM surged to 169% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** SYM price down 6.0% with lower than average volume (1.70M vs 2.49M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
