---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: WATCHLIST
net_score: -72.36
quant_composite_score: 13.82
market_cap: 4867606646.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 43.7
s5_dtc: 3.93
s5_pc_vol: 0.368
s5_em_5d_pct: 13.95
s5_div: 0.21
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ddd93d52d1756ec56be0f8c89cfffafaa9f21ed00c3d7d2da91c64cf5a0d000d
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -72.36 / 13.82 |
| Market Cap | $4.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 95.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.248 / 1.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7193 / 0.9840 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 52.63% / 150 / 46 |
| 25d Skew Norm / 5d Delta | 0.1218 / N/A |
| 25d Call Wing (Spread / OI) | 83.33% / 89.0 |
| 25d Put Wing (Spread / OI) | 53.06% / 74.0 |
| Risk Note |  | convexity_gate: spread 52.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 8, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 43.7% | 3.93 | 0.3681 | 13.95% | 0.21 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.86 sits 120% above current price $95.78 for AVAV (24 analysts)
- **[medium] `options_skew_extreme`:** AVAV 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** AVAV price up 4.8% with lower than average volume (710.52K vs 1.25M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
