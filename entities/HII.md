---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 55.57
quant_composite_score: 77.79
market_cap: 12156769510.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.19
s5_sv_pct: 74.03
s5_dtc: 4.03
s5_pc_vol: 0.96
s5_em_5d_pct: 3.78
s5_div: 0.13
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 983942ed347bf64ded82a1d449f8e65def3e95f04aed0dbb74bccb3a2ec7066c
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.57 / 77.79 |
| Market Cap | $12.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 308.50 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.576 / 0.043 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4045 / 0.2714 / 1.490 |
| Primary 0.45d Spread / OI / DTE | 17.56% / 10 / 57 |
| 25d Skew Norm / 5d Delta | 0.1201 / -0.0906 |
| 25d Call Wing (Spread / OI) | 29.73% / 1.0 |
| 25d Put Wing (Spread / OI) | 42.42% / 0.0 |
| Risk Note |  | convexity_gate: OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.00%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13140 chars / No |
| Customer Concentration | 100.0% |
| Primary Risk | No bull traps. Strong backlog ($86B), raised guidance, margin inflection. AltmanZ 2.94 is acceptable for defense prime. 100% Govt concentration is structural, not a churn risk. |
| Tribunal Summary | Thesis holds. Defense prime with 100% gov revenue is standard. Key risk is political budget cuts, not operational. Q3 results beat, guidance raised, margins improving. AltmanZ 2.94 is safe. Thin short wing is a liquidity risk, not a fundamental kill. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.19 | 74.03% | 4.03 | 0.9597 | 3.78% | 0.1296 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HII price up 3.1% with significantly lower volume (0 vs 401.85K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** HII 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.33) while the share price fell 2.6% on Dec 15

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
