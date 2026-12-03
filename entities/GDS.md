---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: MIRAGE_SHORT
net_score: -80.78
quant_composite_score: 9.61
market_cap: 2422857542.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -4.01
s5_sv_pct: 58.89
s5_dtc: 4.97
s5_pc_vol: 0.089
s5_em_5d_pct: 13.4
s5_div: 0.206
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: 38e2c104cc93f5c9df289acbcb50b61cff509079fe908d3e49e245d6932c0bbb
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -80.78 / 9.61 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.49 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.045 / 0.998 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -8, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 10710 chars / No |
| Customer Concentration | 80.0% |
| Primary Risk | High utilization (80%+), 100% committed capacity, and top-tier customer concentration (top 3 China clouds) create a strong revenue floor. Despite low AltmanZ, the business model is robust with no churn risk in the 30-60 DTE window. |
| Tribunal Summary | PUT thesis faces bear-trap risk from fortress-like operational metrics: 80%+ revenue from top 3 customers, 100% committed capacity, and historic utilization rates. Low AltmanZ reflects leverage, not operational fragility. Short squeeze risk elevated by 34% short volume and analyst divergence. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 58.89% | 4.97 | 0.0893 | 13.4% | 0.2059 | None |

### PRO Anomalies
- **[high] `company_kpi_trend`:** GDS: Total Area Committed and Pre-committed (sqm) up 25.5% year over year, Q3 2025 to Q3 2026 (favorable)
- **[medium] `company_kpi_trend`:** GDS: Area Utilized (sqm) up 15.3% year over year, Q3 2025 to Q3 2026 (favorable)
- **[medium] `company_kpi_trend`:** GDS: Utilization Rate for Area in Service up 6.8 points year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
