---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -5.7
quant_composite_score: 47.15
market_cap: 11741974066.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.27
s5_sv_pct: 34.29
s5_dtc: 2.3
s5_pc_vol: 0.407
s5_em_5d_pct: 10.52
s5_div: -0.083
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ce8f2071290886d0f3fb9575f4e36477536dbf7b70c2f8337e3ff2e4c7d7eb6e
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.70 / 47.15 |
| Market Cap | $11.74B (Sweet Spot $2B-$80B: Yes) |
| Price | 125.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.574 / 0.623 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7273 / 1.0063 / 0.723 |
| Primary 0.45d Spread / OI / DTE | 28.02% / 2 / 58 |
| 25d Skew Norm / 5d Delta | 0.0426 / -0.0497 |
| 25d Call Wing (Spread / OI) | 55.21% / 1.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 77.0 |
| Risk Note |  | convexity_gate: spread 28.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.10%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.27 | 34.29% | 2.3 | 0.4074 | 10.52% | -0.0828 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MXL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $187.82 was 60% above SMTC's recorded price of $117.24 (17 analysts)
- **[medium] `price_sentiment_divergence`:** SMTC price down 4.5% with significantly lower volume (0 vs 1.87M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** SMTC sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 21
<!-- STAGE5_END -->
