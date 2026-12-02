---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -66.69
quant_composite_score: 16.65
market_cap: 6383776221.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.92
s5_sv_pct: 44.85
s5_dtc: 4.79
s5_pc_vol: 0.44
s5_em_5d_pct: 9.01
s5_div: 0.093
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: cbf2889091d6c8ebf4e30e198e90bffdbfa05457eb3887c9d087e6d02a213af4
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -66.69 / 16.65 |
| Market Cap | $6.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.81 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.169 / 0.853 |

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

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.92 | 44.85% | 4.79 | 0.4401 | 9.01% | 0.0935 | None |

### PRO Anomalies
- **[high] `company_kpi_trend`:** MP: Magnetics Segment Adjusted EBITDA down 43.6% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[high] `company_kpi_trend`:** MP: Materials Segment Revenue up 322.0% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** MP: NdPr Oxide Production (metric tons) up 41.2% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
