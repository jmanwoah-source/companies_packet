---
ticker: SYM
name: "Symbotic Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 71.27
quant_composite_score: 85.64
market_cap: 20764241806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 49.25
s5_dtc: 6.14
s5_pc_vol: 1.765
s5_em_5d_pct: 9.14
s5_div: -0.053
s5_wc_mat: 0.619
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a4d6c47e7d28abf5ff893a255e338f924930e5ec61642e8a36d7a18cddb26bcc
---

# Symbotic Inc. (SYM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.27 / 85.64 |
| Market Cap | $20.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.897 / 0.138 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5162 / 0.8137 / 0.634 |
| Primary 0.45d Spread / OI / DTE | 121.21% / 2 / 42 |
| 25d Skew Norm / 5d Delta | 0.1304 / 0.1005 |
| 25d Call Wing (Spread / OI) | 190.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 3.0 |
| Risk Note |  | convexity_gate: spread 121.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.28%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 77% / -12.0 |
| 10-K Corpus / Degraded | 8038 chars / No |
| Primary Risk | Backlog heavily concentrated in Walmart ($7B). Loss or delay of this single customer would devastate revenue and thesis. |
| Tribunal Summary | Bull trap risk stems from extreme customer concentration. Walmart represents ~31% of total backlog. A churn or delay in this single relationship creates severe downside risk for a long call setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 49.25% | 6.14 | 1.765 | 9.14% | -0.0533 | 0.619 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.78 was 70% above SYM's recorded price of $32.72 (16 analysts)
- **[medium] `sentiment_price_divergence`:** SYM sentiment reads bearish (-0.43) while the share price rose 4.2% on Dec 17
- **[medium] `price_sentiment_divergence`:** SYM price up 4.2% with significantly lower volume (0 vs 3.27M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-23, mat=0.619)
- [MODIFIED] •We have achieved profitability, but we have not always been profitable in the past and we may not be able to sustain or increase our profitability in the future.
- [MODIFIED] •We depend heavily on our largest customer, and therefore, our success is heavily dependent on its ability to grow its business and its adoption of our systems.
<!-- STAGE5_END -->
