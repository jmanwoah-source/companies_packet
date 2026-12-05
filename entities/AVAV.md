---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: WATCHLIST
net_score: -63.27
quant_composite_score: 18.36
market_cap: 5288402042.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.12
s5_sv_pct: 40.09
s5_dtc: 3.93
s5_pc_vol: 0.068
s5_em_5d_pct: 12.23
s5_div: -0.341
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_earnings
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4acba14b38ff295a50dc1753d2734aadac208fdd035793b58753147f136c640c
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -63.27 / 18.36 |
| Market Cap | $5.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.06 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.297 / 0.931 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8065 / 0.9586 / 0.841 |
| Primary 0.45d Spread / OI / DTE | 76.74% / 0 / 49 |
| 25d Skew Norm / 5d Delta | -0.0107 / -0.1540 |
| 25d Call Wing (Spread / OI) | 117.70% / 0.0 |
| 25d Put Wing (Spread / OI) | 110.13% / 0.0 |
| Risk Note |  | convexity_gate: spread 76.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 3, tag: EARNINGS_BINARY_AVOID)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.12 | 40.09% | 3.93 | 0.0676 | 12.23% | -0.341 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RDW]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.86 was 94% above AVAV's $108.66 price on Dec 4 (24 analysts)
- **[high] `options_pc_ratio_extreme`:** AVAV put/call volume ratio fell to the 1st percentile of its 1-year range (0.07): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** AVAV 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
