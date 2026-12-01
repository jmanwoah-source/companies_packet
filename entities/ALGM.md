---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 49.84
quant_composite_score: 74.92
market_cap: 5305441350.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 45.83
s5_dtc: 3.66
s5_pc_vol: 0.765
s5_em_5d_pct: 11.0
s5_div: 0.336
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d5e0f5b4b53cfd49fb3e8469801185a61564e034d5df18cb478483e7c1dbc463
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.84 / 74.92 |
| Market Cap | $5.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.722 / 0.257 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7059 / 1.1483 / 0.615 |
| Primary 0.45d Spread / OI / DTE | 23.08% / 171 / 46 |
| 25d Skew Norm / 5d Delta | 0.0747 / N/A |
| 25d Call Wing (Spread / OI) | 47.62% / 308.0 |
| 25d Put Wing (Spread / OI) | 63.83% / 115.0 |
| Risk Note |  | convexity_gate: spread 23.1% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.49%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=52 C=85 fin=67 mc=5253226110 kill=5% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 45.83% | 3.66 | 0.7655 | 11.0% | 0.3361 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.64 sits 67% above current price $28.45 for ALGM (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price up 4.9% with lower than average volume (1.19M vs 2.18M average, 0.5x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** ALGM: Non-GAAP Diluted EPS up 100.0% year over year, Q2 FY2026 to Q2 FY2027 (favorable)
<!-- STAGE5_END -->
