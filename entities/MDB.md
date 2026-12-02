---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 75.94
quant_composite_score: 87.97
market_cap: 25747868471.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -27.35
s5_sv_pct: 46.07
s5_dtc: 2.29
s5_pc_vol: 0.748
s5_em_5d_pct: 11.27
s5_div: 0.111
s5_wc_mat: 0.158
s5_updated: "2026-12-02"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_convexity
wiki_state_hash: c2a565f64e40166c0276a9903bd1a43cf5a93ba959eca50cdf6193fae3d0246e
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 75.94 / 87.97 |
| Market Cap | $25.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 320.12 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.933 / 0.087 |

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

- Earnings: 2026-12-01 (days: -1, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (1.36%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9982 chars / No |
| Primary Risk | Strong fundamentals (AltmanZ 20.27, +30.8% OpInc). No dilution, churn, or inventory stall. Clean CALL setup with accelerating growth and fortress balance sheet. |
| Tribunal Summary | Risk: AI adoption uncertainty and potential guidance misses. However, current momentum (Atlas +28.7%) and strong balance sheet (AltmanZ 20.27) outweigh binary risks for 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -27.35 | 46.07% | 2.29 | 0.7475 | 11.27% | 0.1111 | 0.158 |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** MDB is trending bearish with a -17.3% price move and negative sentiment shift
- **[high] `company_kpi_trend`:** MDB: Non-GAAP Operating Income up 30.8% year over year, Q3 FY2026 to Q3 FY2027 (favorable)
- **[high] `company_kpi_trend`:** MDB: Atlas Revenue up 28.7% year over year, Q3 FY2026 to Q3 FY2027 (favorable)
<!-- STAGE5_END -->
