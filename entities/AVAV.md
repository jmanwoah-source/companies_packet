---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -72.7
quant_composite_score: 13.65
market_cap: 6902467474.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.06
s5_sv_pct: 44.17
s5_dtc: 4.39
s5_pc_vol: 0.592
s5_em_5d_pct: 9.21
s5_div: -0.061
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 236515c1b21296af8e223881a2f576d84bc0afc340a2640b9ec8bae5ea1d8c6e
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.70 / 13.65 |
| Market Cap | $6.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 135.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.300 / 1.084 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5640 / 1.2486 / 0.452 |
| Primary 0.45d Spread / OI / DTE | 61.44% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1323 / 0.0784 |
| 25d Call Wing (Spread / OI) | 85.38% / 38.0 |
| 25d Put Wing (Spread / OI) | 105.88% / 0.0 |
| Risk Note |  | convexity_gate: spread 61.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: JEDI (3.66%), SHLD (0.89%)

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.06 | 44.17% | 4.39 | 0.5919 | 9.21% | -0.0615 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $202.36 was 63% above AVAV's recorded price of $123.46 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.45) while the share price fell 3.2% on Dec 16
- **[medium] `price_sentiment_divergence`:** AVAV price down 3.2% with lower than average volume (1.44M vs 1.97M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
