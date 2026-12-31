---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 62.38
quant_composite_score: 81.19
market_cap: 12695844411.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.52
s5_sv_pct: 53.02
s5_dtc: 3.47
s5_pc_vol: 0.874
s5_em_5d_pct: 3.99
s5_div: 0.016
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b1b0c8a559eaf7a7c7b80ef56fe4cda78377dbc2de5c0f0ff39dd575d67f72e9
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.38 / 81.19 |
| Market Cap | $12.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 322.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.702 / 0.081 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4096 / 0.2605 / 1.572 |
| Primary 0.45d Spread / OI / DTE | 21.62% / 12 / 50 |
| 25d Skew Norm / 5d Delta | 0.0105 / N/A |
| 25d Call Wing (Spread / OI) | 41.73% / 7.0 |
| 25d Put Wing (Spread / OI) | 44.03% / 2.0 |
| Risk Note |  | convexity_gate: spread 21.6%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (2.03%)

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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.52 | 53.02% | 3.47 | 0.8741 | 3.99% | 0.0156 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** HII put/call volume ratio fell to the 1st percentile of its 1-year range (0.05): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 38% of volume, well above its 20-day avg of 24%
- **[medium] `options_skew_extreme`:** HII 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
