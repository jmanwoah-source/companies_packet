---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 35.96
quant_composite_score: 67.98
market_cap: 10680749214.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.81
s5_sv_pct: 46.49
s5_dtc: 2.35
s5_pc_vol: 0.907
s5_em_5d_pct: 6.46
s5_div: 0.17
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
wiki_state_hash: 855301840a9192d84cd38740223f5d999e673b44e16f6b5a793dc7cd14459a0e
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 35.96 / 67.98 |
| Market Cap | $10.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 116.57 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.690 / 0.370 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.81 | 46.49% | 2.35 | 0.9068 | 6.46% | 0.1703 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $196.69 was 49% above BWXT's $131.97 price on Dec 4 (16 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on BWXT surged to 28% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** BWXT price up 2.7% with significantly lower volume (396.34K vs 1.20M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
