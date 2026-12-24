---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -65.0
quant_composite_score: 17.5
market_cap: 6978794741.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.51
s5_sv_pct: 44.83
s5_dtc: 4.39
s5_pc_vol: 1.094
s5_em_5d_pct: 8.25
s5_div: 0.062
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2dab82922c4f6ae5fec2835140d13fec71487800934fb38415a7e160bff03b13
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.00 / 17.50 |
| Market Cap | $6.98B (Sweet Spot $2B-$80B: Yes) |
| Price | 137.33 |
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

- Earnings: 2026-12-08 (days: -16, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (3.56%), SHLD (0.88%)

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.51 | 44.83% | 4.39 | 1.0939 | 8.25% | 0.0622 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $201.32 was 46% above AVAV's recorded price of $137.47 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.67) while the share price fell 1.4% on Dec 23
- **[medium] `volume_drop_anomaly`:** AVAV shows unusual volume drop: 735.92K vs 2.07M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
