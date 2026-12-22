---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 2.65
quant_composite_score: 51.32
market_cap: 12461943044.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.02
s5_sv_pct: 64.7
s5_dtc: 2.83
s5_pc_vol: 0.375
s5_em_5d_pct: 5.84
s5_div: 0.089
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 57a4eec2a0a6fec235164bb59a070ecca1dd037b4dec39b8d674d0d04f0ae79e
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.65 / 51.32 |
| Market Cap | $12.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 136.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.495 / 0.472 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4207 / 0.4467 / 0.942 |
| Primary 0.45d Spread / OI / DTE | 33.85% / 854 / 59 |
| 25d Skew Norm / 5d Delta | 0.1131 / 0.0168 |
| 25d Call Wing (Spread / OI) | 91.47% / 118.0 |
| 25d Put Wing (Spread / OI) | 40.96% / 181.0 |
| Risk Note |  | convexity_gate: spread 33.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.11%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-06T22:37Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 68.0% |
| Primary Risk | The primary structural risk is the 68% reliance on U.S. Government contracts subject to annual Congressional appropriations and potential termination for convenience, which creates a binary funding risk that cannot be fully de-risked by backlog due to the political nature of the funding source. |
| Tribunal Summary | BWXT's long thesis is structurally tethered to the U.S. federal budget, with 68% of revenue derived from government contracts that are subject to annual appropriation and termination for convenience. While the company reports a strong Altman Z-score (6.74) and positive gross margin momentum (+139 bps QoQ), the lack of a PSFV carveout (0.0976) indicates that the current growth is not sufficiently decoupled from share count growth to justify a 'fortress' rating against dilution risks. The 0.18% YoY share count increase is minimal, but the absence of a documented backlog-to-revenue ratio in the p |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.02 | 64.7% | 2.83 | 0.3751 | 5.84% | 0.0889 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.67 was 48% above BWXT's recorded price of $133.09 (15 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BWXT surged to 25% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** BWXT price up 3.5% with significantly lower volume (0 vs 1.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
