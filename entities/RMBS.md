---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 82.61
quant_composite_score: 91.3
market_cap: 7861917360.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.88
s5_sv_pct: 43.33
s5_dtc: 2.52
s5_pc_vol: 2.469
s5_em_5d_pct: 11.07
s5_div: 0.514
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e2bf61cf7ea59f4d14ccccef490b49610e4dfb33dda19e575bd4e38c6e356452
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 82.61 / 91.30 |
| Market Cap | $7.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 73.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.048 / 0.048 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6673 / 1.1907 / 0.560 |
| Primary 0.45d Spread / OI / DTE | 34.62% / 107 / 45 |
| 25d Skew Norm / 5d Delta | 0.1747 / N/A |
| 25d Call Wing (Spread / OI) | 29.21% / 69.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 284.0 |
| Risk Note |  | convexity_gate: spread 34.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7845 chars / No |
| Primary Risk | Clean bull case: Record Q3 results, strong balance sheet (AltmanZ 35.73), no dilution/churn risks. Thin short wing is minor liquidity risk. |
| Tribunal Summary | Thesis holds. Record Q3 execution, fortress balance sheet, and AI tailwinds support CALL. Thin short wing limits upside liquidity but fundamental momentum is strong. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.88 | 43.33% | 2.52 | 2.4688 | 11.07% | 0.5137 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $140.57 sits 84% above current price $76.15 for RMBS (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** RMBS put/call volume ratio reached the 98th percentile of its 1-year range (2.47): put activity is unusually heavy relative to this stock's own history.
- **[high] `company_kpi_trend`:** RMBS: Non-GAAP Diluted EPS up 35.5% year over year, Q3 2025 to Q3 2026 (favorable)

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
