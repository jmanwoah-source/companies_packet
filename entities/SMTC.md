---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 67.13
quant_composite_score: 83.56
market_cap: 9880624560.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.17
s5_sv_pct: 49.83
s5_dtc: 2.22
s5_pc_vol: 0.239
s5_em_5d_pct: 12.37
s5_div: 0.247
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 6bda109dbdfbe5dba90f7e674fa77e0d51ff4aa2450d59a152f5967f9f441c1c
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 67.13 / 83.56 |
| Market Cap | $9.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.37 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.093 / 0.402 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8611 / 1.4695 / 0.586 |
| Primary 0.45d Spread / OI / DTE | 23.20% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1316 / 0.0511 |
| 25d Call Wing (Spread / OI) | 55.56% / 0.0 |
| 25d Put Wing (Spread / OI) | 30.63% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: XSD (1.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.17 | 49.83% | 2.22 | 0.2392 | 12.37% | 0.2471 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SMTC sentiment reads bullish (1.00) while the share price fell 4.0% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 was 82% above SMTC's recorded price of $105.37 (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMTC price up 5.9% with lower than average volume (1.94M vs 3.34M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
