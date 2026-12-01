---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 19.17
quant_composite_score: 59.59
market_cap: 10680749214.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 7.18
s5_sv_pct: 50.42
s5_dtc: 2.35
s5_pc_vol: 0.487
s5_em_5d_pct: 7.22
s5_div: 0.566
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 8b308eb7b0b9007d64a6cc2a18ebeea62fb49207f1e46bc2de84fd3df5554e7e
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.17 / 59.59 |
| Market Cap | $10.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 116.57 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.648 / 0.483 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4589 / 0.6479 / 0.708 |
| Primary 0.45d Spread / OI / DTE | 8.33% / 253 / 45 |
| 25d Skew Norm / 5d Delta | 0.1277 / N/A |
| 25d Call Wing (Spread / OI) | 8.96% / 215.0 |
| 25d Put Wing (Spread / OI) | 8.40% / 178.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (1.71%)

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.18 | 50.42% | 2.35 | 0.4873 | 7.22% | 0.5658 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $199.19 sits 66% above current price $119.88 for BWXT (16 analysts)
- **[medium] `price_sentiment_divergence`:** BWXT price up 2.7% with significantly lower volume (396.34K vs 1.20M average, 0.3x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** BWXT shows unusual volume drop: 396.34K vs 1.20M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
