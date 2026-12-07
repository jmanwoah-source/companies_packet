---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -61.41
quant_composite_score: 19.3
market_cap: 5288402042.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.09
s5_sv_pct: 47.32
s5_dtc: 3.93
s5_pc_vol: 0.129
s5_em_5d_pct: 12.51
s5_div: -0.263
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- signal/skew_extreme
wiki_state_hash: 3a8b11d055c8fe7877d8ad5995fe25e221d4a85a3f6a47655a52db18afdbd344
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.41 / 19.30 |
| Market Cap | $5.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.06 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.201 / 0.809 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8262 / 0.8148 / 1.014 |
| Primary 0.45d Spread / OI / DTE | 49.71% / 3458 / 39 |
| 25d Skew Norm / 5d Delta | 0.0894 / 0.1213 |
| 25d Call Wing (Spread / OI) | 84.30% / 94.0 |
| 25d Put Wing (Spread / OI) | 51.69% / 146.0 |
| Risk Note |  | convexity_gate: spread 49.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: JEDI (2.70%), SHLD (0.70%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.09 | 47.32% | 3.93 | 0.1292 | 12.51% | -0.2632 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** AVAV put/call volume ratio fell to the 1st percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.86 was 102% above AVAV's recorded price of $104.06 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** AVAV put/call volume ratio fell to the 1st percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
