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
s5_d30: 14.67
s5_sv_pct: 45.12
s5_dtc: 4.39
s5_pc_vol: 0.477
s5_em_5d_pct: 8.45
s5_div: 0.089
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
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
- signal/sympathy_lag
wiki_state_hash: 547ec6033bd00b229dcd9928299e3cdaad656abcbc0e93489e77297c67656f08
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
| IV 45d / RV 20d / Vol Ratio | 0.6016 / 1.1732 / 0.513 |
| Primary 0.45d Spread / OI / DTE | 67.94% / 41 / 58 |
| 25d Skew Norm / 5d Delta | 0.0615 / -0.1307 |
| 25d Call Wing (Spread / OI) | 50.00% / 61.0 |
| 25d Put Wing (Spread / OI) | 42.42% / 13.0 |
| Risk Note |  | convexity_gate: spread 67.9%; OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-08 (days: -15, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[KTOS]], [[ONDS]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.67 | 45.12% | 4.39 | 0.4767 | 8.45% | 0.0887 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ONDS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $201.32 was 44% above AVAV's recorded price of $139.39 (24 analysts)
- **[medium] `sentiment_price_divergence`:** AVAV sentiment reads bullish (0.33) while the share price fell 2.7% on Dec 22
- **[medium] `price_sentiment_divergence`:** AVAV price down 2.7% with significantly lower volume (981.76K vs 2.08M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
