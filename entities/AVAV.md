---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -64.99
quant_composite_score: 17.51
market_cap: 6880208403.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 42.82
s5_dtc: 2.72
s5_pc_vol: 0.474
s5_em_5d_pct: 8.11
s5_div: -0.11
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 58b72a7502adca299a93dae0a068b55b33e582ff51eb89375f13f145fca9399e
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.99 / 17.51 |
| Market Cap | $6.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 135.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.311 / 0.970 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6019 / 1.1731 / 0.513 |
| Primary 0.45d Spread / OI / DTE | 20.32% / 41 / 57 |
| 25d Skew Norm / 5d Delta | 0.0199 / -0.1723 |
| 25d Call Wing (Spread / OI) | 25.00% / 61.0 |
| 25d Put Wing (Spread / OI) | 14.29% / 136.0 |
| Risk Note |  | convexity_gate: spread 20.3%; OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (3.43%), SHLD (0.84%)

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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 42.82% | 2.72 | 0.4736 | 8.11% | -0.1102 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $201.32 was 48% above AVAV's recorded price of $135.39 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (1.00) while the share price fell 1.5% on Dec 24
- **[high] `volume_drop_anomaly`:** AVAV shows unusual volume drop: 388.79K vs 2.02M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
