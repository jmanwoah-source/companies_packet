---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -10.19
quant_composite_score: 44.9
market_cap: 11741974066.0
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
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c775364e39694ccaf2f15694df24b4ab5248f54108036b26800d86cd45cc8625
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -10.19 / 44.90 |
| Market Cap | $11.74B (Sweet Spot $2B-$80B: Yes) |
| Price | 125.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.536 / 0.623 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7104 / 1.2859 / 0.552 |
| Primary 0.45d Spread / OI / DTE | 28.87% / 4 / 60 |
| 25d Skew Norm / 5d Delta | 0.0928 / -0.0523 |
| 25d Call Wing (Spread / OI) | 60.87% / 0.0 |
| 25d Put Wing (Spread / OI) | 44.27% / 0.0 |
| Risk Note |  | convexity_gate: spread 28.9%; OI 4 < 100 |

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
