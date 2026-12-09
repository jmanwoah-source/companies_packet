---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -64.47
quant_composite_score: 17.77
market_cap: 5288402042.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.62
s5_sv_pct: 52.65
s5_dtc: 3.93
s5_pc_vol: 0.291
s5_em_5d_pct: 12.44
s5_div: -0.076
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 1b311d84ef627e94c2b74665ec4fe508c9751e86327d22840bc143a441b861be
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.47 / 17.77 |
| Market Cap | $5.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.381 / 1.032 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6098 / 0.7074 / 0.862 |
| Primary 0.45d Spread / OI / DTE | 8.99% / 1027 / 37 |
| 25d Skew Norm / 5d Delta | 0.0462 / 0.0569 |
| 25d Call Wing (Spread / OI) | 50.00% / 715.0 |
| 25d Put Wing (Spread / OI) | 114.29% / 236.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -1, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.62 | 52.65% | 3.93 | 0.2908 | 12.44% | -0.0763 | 0.0 |

### PRO Anomalies
- **[high] `volume_spike_anomaly`:** AVAV shows unusual volume spike: 4.96M vs 1.58M average (3.1x normal), indicating increased interest or potential news catalyst
- **[high] `mentions_3std_deviation`:** AVAV Mentions is significantly above, 4.8 standard deviations above baseline (current: 49.00, baseline: 9.57)
- **[medium] `mention_anomaly`:** AVAV experiencing significant mention volume spike: 49 mentions (3.5σ above its recent baseline)
<!-- STAGE5_END -->
