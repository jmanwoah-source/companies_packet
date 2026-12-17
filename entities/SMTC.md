---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -35.74
quant_composite_score: 32.13
market_cap: 9770912775.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 24.08
s5_sv_pct: 43.5
s5_dtc: 2.3
s5_pc_vol: 1.662
s5_em_5d_pct: 11.55
s5_div: -0.031
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 79eb6fbc88393939131d5671c623c19584f641676ef0e8ee4bb59f82d6539336
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.74 / 32.13 |
| Market Cap | $9.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.398 / 0.716 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7585 / 1.2765 / 0.594 |
| Primary 0.45d Spread / OI / DTE | 38.15% / 1 / 43 |
| 25d Skew Norm / 5d Delta | 0.1426 / 0.0349 |
| 25d Call Wing (Spread / OI) | 61.73% / 0.0 |
| 25d Put Wing (Spread / OI) | 20.95% / 0.0 |
| Risk Note |  | convexity_gate: spread 38.2%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.94%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.08 | 43.5% | 2.3 | 1.6616 | 11.55% | -0.0306 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $188.63 was 63% above SMTC's recorded price of $115.51 (16 analysts)
- **[medium] `options_skew_extreme`:** SMTC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SMTC price up 7.8% with lower than average volume (1.44M vs 1.88M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
