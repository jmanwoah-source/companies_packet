---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: WATCHLIST
net_score: -66.76
quant_composite_score: 16.62
market_cap: 4867606646.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.58
s5_sv_pct: 45.71
s5_dtc: 3.93
s5_pc_vol: 0.337
s5_em_5d_pct: 11.48
s5_div: -0.214
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 4ab377fd5009131e4b4aab667eac410b704b33a0ce591d829cfde4230794325b
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -66.76 / 16.62 |
| Market Cap | $4.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 95.78 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.207 / 0.892 |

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

- Earnings: 2026-12-08 (days: 6, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (2.63%), SHLD (0.57%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 80.0% |
| Primary Risk | Structural erosion of the Space segment value proposition evidenced by a $241M goodwill impairment triggered by a stop-work order and termination for convenience, compounded by a 565 bps QoQ gross margin collapse and negative PSFV (-0.0056) indicating dilution is not funding growth (De-risking Rule  |
| Tribunal Summary | The long thesis is structurally compromised by the explicit admission that the Space reporting unit's carrying value exceeded fair value due to a stop-work order and customer termination, resulting in a $241M impairment. This is not a temporary dip but a signal of failed commercialization or program cancellation in a core growth pillar. Concurrently, gross margins have collapsed by over 560 bps quarter-over-quarter, suggesting severe cost overruns or pricing pressure that the company cannot currently absorb. With a negative PSFV and no backlog carveout, the 6.27% YoY share dilution is dilutive |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.58 | 45.71% | 3.93 | 0.3374 | 11.48% | -0.2136 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.86 sits 104% above current price $102.93 for AVAV (24 analysts)
- **[medium] `earnings_upcoming`:** Aerovironment Inc. (AVAV) reports earnings on 2026-12-08 (after close). Estimated EPS: $0.42 (Q2 2027)
- **[medium] `options_skew_extreme`:** AVAV 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
