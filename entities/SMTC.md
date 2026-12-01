---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 37.11
quant_composite_score: 68.55
market_cap: 9129520123.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.18
s5_sv_pct: 45.38
s5_dtc: 2.22
s5_pc_vol: 0.373
s5_em_5d_pct: 13.2
s5_div: 0.148
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d37371c0393c671e6ef699ddbac81d7e69145732ebe77b4d270cc7858b72fe7b
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 37.11 / 68.55 |
| Market Cap | $9.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 97.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.727 / 0.396 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8670 / 1.4041 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 21.95% / 58 / 46 |
| 25d Skew Norm / 5d Delta | 0.1046 / N/A |
| 25d Call Wing (Spread / OI) | 42.86% / 164.0 |
| 25d Put Wing (Spread / OI) | 36.89% / 143.0 |
| Risk Note |  | convexity_gate: spread 22.0%; OI 58 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: XSD (1.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.18 | 45.38% | 2.22 | 0.373 | 13.2% | 0.148 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 sits 97% above current price $97.36 for SMTC (15 analysts)
- **[medium] `options_skew_extreme`:** SMTC 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SMTC price up 4.8% with lower than average volume (2.05M vs 3.33M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
