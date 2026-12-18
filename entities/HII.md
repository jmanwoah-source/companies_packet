---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 63.07
quant_composite_score: 81.54
market_cap: 12163468540.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 70.59
s5_dtc: 4.03
s5_pc_vol: 0.791
s5_em_5d_pct: 3.99
s5_div: -0.2
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 9d1039c886b2467d1a5b520431b82fa3a072c83c091814b9fa44548f46937a0d
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.07 / 81.54 |
| Market Cap | $12.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 308.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.731 / 0.099 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2819 / 0.2570 / 1.097 |
| Primary 0.45d Spread / OI / DTE | 29.51% / 31 / 28 |
| 25d Skew Norm / 5d Delta | 0.2107 / N/A |
| 25d Call Wing (Spread / OI) | 53.66% / 17.0 |
| 25d Put Wing (Spread / OI) | 96.30% / 5.0 |
| Risk Note |  | convexity_gate: spread 29.5%; OI 31 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.02%)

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 70.59% | 4.03 | 0.7907 | 3.99% | -0.2 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HII 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.33) while the share price fell 2.6% on Dec 15
- **[medium] `sentiment_price_divergence`:** HII sentiment reads bullish (0.67) while the share price fell 2.6% on Dec 15

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
