---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -79.39
quant_composite_score: 10.3
market_cap: 6383776221.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.53
s5_sv_pct: 48.26
s5_dtc: 4.79
s5_pc_vol: 0.242
s5_em_5d_pct: 9.07
s5_div: 0.061
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 474c902b3795dc63192fe32aa5a8ad70ca8fb25b0c328da219868547b68eef58
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -79.39 / 10.30 |
| Market Cap | $6.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.81 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.170 / 1.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5300 / 0.7084 / 0.748 |
| Primary 0.45d Spread / OI / DTE | 102.66% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.2123 / 0.1015 |
| 25d Call Wing (Spread / OI) | 198.19% / 0.0 |
| 25d Put Wing (Spread / OI) | 34.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 102.7%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.53 | 48.26% | 4.79 | 0.2419 | 9.07% | 0.0608 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.50 sat 58% above MP's price of $40.70 when this signal was computed (16 analysts)
- **[high] `company_kpi_trend`:** MP: Magnetics Segment Adjusted EBITDA down 43.6% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[high] `company_kpi_trend`:** MP: Materials Segment Revenue up 322.0% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
