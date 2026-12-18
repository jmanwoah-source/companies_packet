---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -76.29
quant_composite_score: 11.86
market_cap: 6902467474.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.48
s5_sv_pct: 46.83
s5_dtc: 4.39
s5_pc_vol: 0.299
s5_em_5d_pct: 8.52
s5_div: 0.157
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: f8f5088a90851d427fa4721d3549ffdc88849efb6680c7136fc49ef082c2a79c
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.29 / 11.86 |
| Market Cap | $6.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 135.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.276 / 1.129 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5604 / 1.2646 / 0.443 |
| Primary 0.45d Spread / OI / DTE | 58.23% / 2 / 42 |
| 25d Skew Norm / 5d Delta | 0.1922 / 0.1242 |
| 25d Call Wing (Spread / OI) | 57.34% / 48.0 |
| 25d Put Wing (Spread / OI) | 101.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 58.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -10, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.48 | 46.83% | 4.39 | 0.2992 | 8.52% | 0.1572 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $201.32 was 50% above AVAV's recorded price of $133.92 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bearish (-0.08) while the share price rose 8.5% on Dec 17
- **[medium] `price_sentiment_divergence`:** AVAV price up 8.5% with significantly lower volume (0 vs 1.96M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
