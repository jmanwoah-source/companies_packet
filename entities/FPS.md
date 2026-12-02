---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -31.61
quant_composite_score: 34.2
market_cap: 5397202786.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 35.04
s5_dtc: 1.38
s5_pc_vol: 1.012
s5_em_5d_pct: 12.3
s5_div: 0.479
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
wiki_state_hash: cda3d8071ffd0f13ada15e5298c935086736f59fe49ede21550124007d17bd26
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.61 / 34.20 |
| Market Cap | $5.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.66 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.356 / 0.634 |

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

- Earnings: 2026-11-12 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.53%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 35.04% | 1.38 | 1.0115 | 12.3% | 0.4793 | None |

### PRO Anomalies
- **[high] `company_kpi_trend`:** FPS: Custom Products Revenue up 72.5% year over year, Q1 FY2026 to Q1 FY2027 (favorable)
- **[high] `company_kpi_trend`:** FPS: Operating Income up 154.1% year over year, Q1 FY2026 to Q1 FY2027 (favorable)
- **[high] `company_kpi_trend`:** FPS: Services Revenue up 114.4% year over year, Q1 FY2026 to Q1 FY2027 (favorable)
<!-- STAGE5_END -->
