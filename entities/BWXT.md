---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -3.57
quant_composite_score: 48.21
market_cap: 12005649563.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.2
s5_sv_pct: 49.17
s5_dtc: 2.83
s5_pc_vol: 0.502
s5_em_5d_pct: 6.19
s5_div: -0.013
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 1cf4fb385fccf5467220fc008d08e164160fe20e28b144e69262fc0427a95fe7
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -3.57 / 48.21 |
| Market Cap | $12.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.480 / 0.511 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4877 / 0.5035 / 0.969 |
| Primary 0.45d Spread / OI / DTE | 32.26% / 558 / 36 |
| 25d Skew Norm / 5d Delta | -0.0193 / N/A |
| 25d Call Wing (Spread / OI) | 62.50% / 372.0 |
| 25d Put Wing (Spread / OI) | 18.80% / 394.0 |
| Risk Note |  | convexity_gate: spread 32.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.05%)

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.2 | 49.17% | 2.83 | 0.5022 | 6.19% | -0.013 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** BWXT sentiment reads bullish (0.25) while the share price fell 4.8% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.67 was 46% above BWXT's recorded price of $135.13 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BWXT surged to 162% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
