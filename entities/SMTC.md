---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.54
quant_composite_score: 44.23
market_cap: 11741974066.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 46.15
s5_sv_pct: 59.87
s5_dtc: 2.3
s5_pc_vol: 1.142
s5_em_5d_pct: 11.13
s5_div: -0.088
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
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
wiki_state_hash: e4cb03d84377674a7662e70c6d4304ed6c0f0419a5cb0ffc0531440ea3417eac
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.54 / 44.23 |
| Market Cap | $11.74B (Sweet Spot $2B-$80B: Yes) |
| Price | 125.22 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.538 / 0.637 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7469 / 1.1461 / 0.652 |
| Primary 0.45d Spread / OI / DTE | 16.84% / 2 / 59 |
| 25d Skew Norm / 5d Delta | 0.0479 / -0.0947 |
| 25d Call Wing (Spread / OI) | 20.22% / 1.0 |
| 25d Put Wing (Spread / OI) | 13.84% / 101.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 46.15 | 59.87% | 2.3 | 1.142 | 11.13% | -0.0878 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** SMTC rose 24.4% over the 5 sessions to Dec 17. Tore Svanberg at Stifel Nicolaus raised its price target to $220 on Oct 5, 66 days before the move began. Of the 8 firms that published a price target on SMTC in the 90 days before the move, 4 had revised upward, 2 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $187.82 was 51% above SMTC's recorded price of $123.62 (17 analysts)
- **[medium] `price_sentiment_divergence`:** SMTC price up 7.0% with significantly lower volume (0 vs 1.92M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
