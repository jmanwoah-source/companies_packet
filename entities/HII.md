---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 80.35
quant_composite_score: 90.18
market_cap: 12417637627.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 75.88
s5_dtc: 2.72
s5_pc_vol: 0.391
s5_em_5d_pct: 4.26
s5_div: 0.564
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: e4e9e24e9d47b10b77a25e3ab87e80b3fe9f67ffd17eb47177eed1fd0953120d
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.35 / 90.18 |
| Market Cap | $12.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 315.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.081 / 0.139 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3552 / 0.3446 / 1.031 |
| Primary 0.45d Spread / OI / DTE | 22.57% / 17 / 39 |
| 25d Skew Norm / 5d Delta | -0.0206 / 0.0272 |
| 25d Call Wing (Spread / OI) | 64.15% / 4.0 |
| 25d Put Wing (Spread / OI) | 49.57% / 3.0 |
| Risk Note |  | convexity_gate: spread 22.6%; OI 17 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.05%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GD]], [[LMT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 75.88% | 2.72 | 0.3913 | 4.26% | 0.5639 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on HII surged to 34% of volume, well above its 20-day avg of 22%
- **[medium] `options_pc_ratio_extreme`:** HII put/call volume ratio reached the 98th percentile of its 1-year range (4.76): put activity is unusually heavy relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** HII shows unusual volume drop: 165.33K vs 374.16K average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Vanguard Discloses Multi-Billion Dollar Stake in Several Large-Cap Stocks *(sent=0.0)*
- Multiple Companies Initiated for Coverage by Wells Fargo & Company *(sent=0.0)*
<!-- STAGE5_END -->
