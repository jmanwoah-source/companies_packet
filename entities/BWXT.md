---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 9.63
quant_composite_score: 54.81
market_cap: 12005649563.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 42.89
s5_dtc: 2.35
s5_pc_vol: 0.349
s5_em_5d_pct: 6.12
s5_div: -0.097
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 65a7b65004dcf5e63436cef6d2da6b14a45b0af0931d10701f5731dd2fcadda5
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.63 / 54.81 |
| Market Cap | $12.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.03 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.683 / 0.601 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4450 / 0.5500 / 0.809 |
| Primary 0.45d Spread / OI / DTE | 14.81% / 252 / 39 |
| 25d Skew Norm / 5d Delta | 0.2407 / 0.1130 |
| 25d Call Wing (Spread / OI) | 26.42% / 128.0 |
| 25d Put Wing (Spread / OI) | 80.92% / 384.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 42.89% | 2.35 | 0.3486 | 6.12% | -0.097 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.67 was 50% above BWXT's recorded price of $131.03 (15 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BWXT surged to 28% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** BWXT price up 2.7% with significantly lower volume (396.34K vs 1.20M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
