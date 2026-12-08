---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -75.9
quant_composite_score: 12.05
market_cap: 5288402042.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -43.71
s5_sv_pct: 43.27
s5_dtc: 3.93
s5_pc_vol: 0.225
s5_em_5d_pct: 12.51
s5_div: -0.129
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: aaa0b0c83765fb779967df8eeaa0fed9240f5b482ef1c3ce7c01fc3128654a94
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.90 / 12.05 |
| Market Cap | $5.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.06 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.127 / 0.972 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7969 / 0.8148 / 0.978 |
| Primary 0.45d Spread / OI / DTE | 10.07% / 215 / 38 |
| 25d Skew Norm / 5d Delta | 0.1552 / 0.1659 |
| 25d Call Wing (Spread / OI) | 71.19% / 182.0 |
| 25d Put Wing (Spread / OI) | 38.38% / 193.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 0, tag: EARNINGS_BINARY_AVOID)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.71 | 43.27% | 3.93 | 0.2252 | 12.51% | -0.129 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $209.61 was 110% above AVAV's recorded price of $99.59 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AVAV surged to 193% of volume, well above its 20-day avg of 25%
- **[medium] `options_pc_ratio_extreme`:** AVAV put/call volume ratio fell to the 4th percentile of its 1-year range (0.23): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
