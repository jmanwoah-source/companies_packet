---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -14.93
quant_composite_score: 42.53
market_cap: 11741974066.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 43.03
s5_sv_pct: 57.98
s5_dtc: 2.3
s5_pc_vol: 0.865
s5_em_5d_pct: 9.9
s5_div: 0.001
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 3150035ee7bcd6e503a5021a9624f8a6062ac2399c8f4eba493232d8ca522d4c
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.93 / 42.53 |
| Market Cap | $11.74B (Sweet Spot $2B-$80B: Yes) |
| Price | 125.22 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.432 / 0.560 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7301 / 0.7106 / 1.027 |
| Primary 0.45d Spread / OI / DTE | 16.92% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0325 / -0.0598 |
| 25d Call Wing (Spread / OI) | 34.67% / 4.0 |
| 25d Put Wing (Spread / OI) | 17.48% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 43.03 | 57.98% | 2.3 | 0.8646 | 9.9% | 0.0009 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $187.82 was 61% above SMTC's recorded price of $116.48 (17 analysts)
- **[medium] `sentiment_price_divergence`:** SMTC sentiment reads bullish (0.88) while the share price fell 0.6% on Dec 23
- **[medium] `price_sentiment_divergence`:** SMTC price down 4.5% with significantly lower volume (0 vs 1.87M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
