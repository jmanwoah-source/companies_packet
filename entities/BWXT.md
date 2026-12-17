---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -14.24
quant_composite_score: 42.88
market_cap: 11531031042.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.32
s5_sv_pct: 32.43
s5_dtc: 2.83
s5_pc_vol: 0.738
s5_em_5d_pct: 6.6
s5_div: 0.195
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: b3cee564b6f35c7db05da5a9cb46cdbed1aac0692a5ce8d8e4ab6b4d2f63db42
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.24 / 42.88 |
| Market Cap | $11.53B (Sweet Spot $2B-$80B: Yes) |
| Price | 125.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.516 / 0.638 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4111 / 0.5343 / 0.769 |
| Primary 0.45d Spread / OI / DTE | 31.19% / 311 / 29 |
| 25d Skew Norm / 5d Delta | 0.0963 / 0.0559 |
| 25d Call Wing (Spread / OI) | 17.28% / 150.0 |
| 25d Put Wing (Spread / OI) | 27.59% / 217.0 |
| Risk Note |  | convexity_gate: spread 31.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (1.94%)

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.32 | 32.43% | 2.83 | 0.7381 | 6.6% | 0.1954 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.67 was 53% above BWXT's recorded price of $128.60 (15 analysts)
- **[medium] `price_sentiment_divergence`:** BWXT price down 6.6% with significantly lower volume (0 vs 1.24M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** BWXT sentiment reads bullish (0.25) while the share price fell 4.8% on Dec 9
<!-- STAGE5_END -->
