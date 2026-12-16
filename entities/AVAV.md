---
ticker: AVAV
name: "AeroVironment, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -55.85
quant_composite_score: 22.08
market_cap: 6902467474.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.78
s5_sv_pct: 43.2
s5_dtc: 4.39
s5_pc_vol: 1.138
s5_em_5d_pct: 9.07
s5_div: 0.071
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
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
wiki_state_hash: ea66906b258d8fb620f8aacba08fc2106d76e61aa00b4352ae17640f6d2ee6fd
---

# AeroVironment, Inc. (AVAV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.85 / 22.08 |
| Market Cap | $6.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 135.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.384 / 0.920 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6785 / 1.2562 / 0.540 |
| Primary 0.45d Spread / OI / DTE | 35.97% / 206 / 30 |
| 25d Skew Norm / 5d Delta | 0.0607 / 0.0068 |
| 25d Call Wing (Spread / OI) | 31.88% / 308.0 |
| 25d Put Wing (Spread / OI) | 77.55% / 306.0 |
| Risk Note |  | convexity_gate: spread 36.0% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -8, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.78 | 43.2% | 4.39 | 1.138 | 9.07% | 0.0706 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $202.36 was 58% above AVAV's recorded price of $127.53 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.65) while the share price fell 2.1% on Dec 15
- **[medium] `price_sentiment_divergence`:** AVAV price down 2.1% with lower than average volume (1.26M vs 1.95M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
