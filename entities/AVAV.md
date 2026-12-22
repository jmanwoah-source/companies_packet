---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -53.64
quant_composite_score: 23.18
market_cap: 6978794741.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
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
wiki_state_hash: 61cd9e850bf0a5672e3f3f56e3b53f643a71320008c74a410f38f2ed56167716
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.64 / 23.18 |
| Market Cap | $6.98B (Sweet Spot $2B-$80B: Yes) |
| Price | 137.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.427 / 0.936 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5756 / 1.1609 / 0.496 |
| Primary 0.45d Spread / OI / DTE | 38.67% / 6 / 59 |
| 25d Skew Norm / 5d Delta | 0.0591 / -0.0732 |
| 25d Call Wing (Spread / OI) | 42.55% / 14.0 |
| 25d Put Wing (Spread / OI) | 45.05% / 13.0 |
| Risk Note |  | convexity_gate: spread 38.7%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -14, tag: POST_EARNINGS_DRIFT)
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
