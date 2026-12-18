---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -22.38
quant_composite_score: 38.81
market_cap: 9770912775.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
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
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2d5e1c9f179fa36d6270eead98ac770a6a4a362837949db8fe750b3b4361893b
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.38 / 38.81 |
| Market Cap | $9.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.437 / 0.630 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7389 / 1.2914 / 0.572 |
| Primary 0.45d Spread / OI / DTE | 20.22% / 2 / 42 |
| 25d Skew Norm / 5d Delta | 0.0923 / N/A |
| 25d Call Wing (Spread / OI) | 46.15% / 4.0 |
| 25d Put Wing (Spread / OI) | 21.85% / 2.0 |
| Risk Note |  | convexity_gate: spread 20.2%; OI 2 < 100 |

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
