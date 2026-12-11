---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 76.95
quant_composite_score: 88.48
market_cap: 23958740545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.25
s5_sv_pct: 48.55
s5_dtc: 6.14
s5_pc_vol: 3.002
s5_em_5d_pct: 9.14
s5_div: 0.053
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d5fce2af05b05f206cc05a260df16c2fc87a1753d8ade00b4135dfe619b6761e
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 76.95 / 88.48 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.001 / 0.135 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6368 / 0.8070 / 0.789 |
| Primary 0.45d Spread / OI / DTE | 127.71% / 122 / 35 |
| 25d Skew Norm / 5d Delta | -0.0308 / 0.3024 |
| 25d Call Wing (Spread / OI) | 88.00% / 150.0 |
| 25d Put Wing (Spread / OI) | 96.30% / 609.0 |
| Risk Note |  | convexity_gate: spread 127.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.25 | 48.55% | 6.14 | 3.0019 | 9.14% | 0.0534 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $56.59 was 77% above SYM's recorded price of $31.97 (16 analysts)
- **[medium] `analyst_called_it`:** SYM fell 21.2% over the 5 sessions to Dec 10. Robert Jamieson at Needham cut its price target to $60 on Sep 15, 79 days before the move began. Of the 5 firms that published a price target on SYM in the 90 days before the move, 2 had revised downward, 1 had revised upward and 2 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** SYM price down 10.2% with significantly lower volume (0 vs 2.80M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
