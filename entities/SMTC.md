---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 54.0
quant_composite_score: 77.0
market_cap: 9129520123.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 17.59
s5_sv_pct: 37.83
s5_dtc: 2.22
s5_pc_vol: 1.216
s5_em_5d_pct: 11.75
s5_div: -0.132
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/skew_extreme
wiki_state_hash: acc12e2101de5691f1a8f3701dba1853aff09f6160dd8589223806c4504def9c
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 54.00 / 77.00 |
| Market Cap | $9.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 97.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.909 / 0.396 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7940 / 1.6521 / 0.481 |
| Primary 0.45d Spread / OI / DTE | 43.96% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0805 / -0.1347 |
| 25d Call Wing (Spread / OI) | 97.56% / 0.0 |
| 25d Put Wing (Spread / OI) | 75.23% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -10, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.59 | 37.83% | 2.22 | 1.2161 | 11.75% | -0.1322 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** SMTC rose 23.8% over the 5 sessions to Dec 2. Roth Capital raised its price target to $220 on Aug 26, 90 days before the move began. Of the 11 firms that published a price target on SMTC in the 90 days before the move, 7 had revised upward, 2 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 sat 79% above SMTC's price of $107.03 when this signal was computed (15 analysts)
- **[medium] `sentiment_price_divergence`:** SMTC sentiment reads bullish (0.50) while the share price fell 0.5% on Dec 2
<!-- STAGE5_END -->
