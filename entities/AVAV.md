---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: WATCHLIST
net_score: -69.85
quant_composite_score: 15.07
market_cap: 4867606646.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.56
s5_sv_pct: 44.61
s5_dtc: 3.93
s5_pc_vol: 0.514
s5_em_5d_pct: 12.3
s5_div: 0.221
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f7b5e889511d368907c5c675cf7454a865793878920a7275db49825a0a32fe89
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -69.85 / 15.07 |
| Market Cap | $4.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 95.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.292 / 1.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7641 / 0.9682 / 0.789 |
| Primary 0.45d Spread / OI / DTE | 16.59% / 116 / 45 |
| 25d Skew Norm / 5d Delta | -0.0319 / N/A |
| 25d Call Wing (Spread / OI) | 90.91% / 175.0 |
| 25d Put Wing (Spread / OI) | 51.16% / 161.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: 7, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.56 | 44.61% | 3.93 | 0.5136 | 12.3% | 0.2208 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `earnings_upcoming`:** Aerovironment Inc. (AVAV) reports earnings on 2026-12-08 (after close). Estimated EPS: $0.42 (Q2 2027)
- **[medium] `analyst_target_divergence`:** Analyst mean target $210.86 sits 110% above current price $100.26 for AVAV (24 analysts)
- **[medium] `options_skew_extreme`:** AVAV 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
