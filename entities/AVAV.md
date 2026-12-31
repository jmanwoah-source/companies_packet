---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -63.2
quant_composite_score: 18.4
market_cap: 6880208403.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -34.21
s5_sv_pct: 43.89
s5_dtc: 2.72
s5_pc_vol: 0.365
s5_em_5d_pct: 9.01
s5_div: 0.001
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 1ee789f8a3c32d8cd6e829936b15594e9b33626f8c3246d847498c8c3a62e8c9
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -63.20 / 18.40 |
| Market Cap | $6.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 135.39 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.266 / 0.899 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6478 / 1.1908 / 0.544 |
| Primary 0.45d Spread / OI / DTE | 16.04% / 14 / 50 |
| 25d Skew Norm / 5d Delta | 0.1462 / N/A |
| 25d Call Wing (Spread / OI) | 45.78% / 30.0 |
| 25d Put Wing (Spread / OI) | 68.00% / 32.0 |
| Risk Note |  | convexity_gate: OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -34.21 | 43.89% | 2.72 | 0.3652 | 9.01% | 0.0014 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $199.20 was 54% above AVAV's recorded price of $128.67 (23 analysts)
- **[medium] `volume_drop_anomaly`:** AVAV shows unusual volume drop: 895.21K vs 1.99M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.13) while the share price fell 3.5% on Dec 28
<!-- STAGE5_END -->
