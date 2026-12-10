---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 63.67
quant_composite_score: 81.84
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
s5_d30: -10.48
s5_sv_pct: 47.13
s5_dtc: 6.14
s5_pc_vol: 0.444
s5_em_5d_pct: 8.52
s5_div: 0.0
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5636902310060f4c3d16406d4b20b40aa78df057d11a149b119272cee0815d09
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.67 / 81.84 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.706 / 0.066 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6836 / 0.7165 / 0.954 |
| Primary 0.45d Spread / OI / DTE | 76.92% / 319 / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 175.76% / 149.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 76.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.48 | 47.13% | 6.14 | 0.4439 | 8.52% | 0.0 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.59 was 59% above SYM's recorded price of $35.59 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SYM surged to 47% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** SYM price down 2.6% with lower than average volume (1.53M vs 2.47M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
