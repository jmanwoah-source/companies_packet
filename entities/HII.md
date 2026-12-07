---
ticker: HII
name: "Huntington Ingalls Industries, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 75.6
quant_composite_score: 87.8
market_cap: 12417637627.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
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
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 6630402e25fd78d7e698dd84932d00e7c0be2573896df6bee877bea81c44016d
---

# Huntington Ingalls Industries, Inc. (HII)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.60 / 87.80 |
| Market Cap | $12.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 315.12 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.978 / 0.139 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
