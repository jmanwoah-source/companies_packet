---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -72.52
quant_composite_score: 13.74
market_cap: 5288402042.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.45
s5_sv_pct: 38.83
s5_dtc: 4.39
s5_pc_vol: 0.575
s5_em_5d_pct: 8.39
s5_div: 0.025
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8c7b7f5f1fca10ccfc281abc2c00b4b417208314e46d8372b0005c92171f0340
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.52 / 13.74 |
| Market Cap | $5.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.301 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6534 / 1.2760 / 0.512 |
| Primary 0.45d Spread / OI / DTE | 9.15% / 340 / 36 |
| 25d Skew Norm / 5d Delta | 0.1189 / 0.1296 |
| 25d Call Wing (Spread / OI) | 22.22% / 733.0 |
| 25d Put Wing (Spread / OI) | 42.62% / 256.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -2, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.45 | 38.83% | 4.39 | 0.5751 | 8.39% | 0.0251 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KTOS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.48) while the share price fell 0.7% on Dec 9
- **[high] `analyst_called_it`:** AVAV rose 35.0% over the 5 sessions to Dec 9. UBS raised its price target to $170 on Sep 10, 83 days before the move began. Of the 8 firms that published a price target on AVAV in the 90 days before the move, 1 had revised upward, 3 had revised downward and 4 left targets unchanged.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AVAV surged to 204% of volume, well above its 20-day avg of 24%
<!-- STAGE5_END -->
