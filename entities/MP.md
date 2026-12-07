---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 20.06
quant_composite_score: 60.03
market_cap: 7070107928.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.1
s5_sv_pct: 58.76
s5_dtc: 4.79
s5_pc_vol: 0.793
s5_em_5d_pct: 9.42
s5_div: 0.128
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
wiki_state_hash: cd765726b66cb1542b960f447ba03be7c3507b74a8b39059563faa09ebb6653a
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.06 / 60.03 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.655 / 0.482 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6722 / 0.6804 / 0.988 |
| Primary 0.45d Spread / OI / DTE | 8.51% / 9430 / 39 |
| 25d Skew Norm / 5d Delta | 0.0025 / -0.2098 |
| 25d Call Wing (Spread / OI) | 13.33% / 6817.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 4005.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.69%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.1 | 58.76% | 4.79 | 0.793 | 9.42% | 0.1276 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.50 was 62% above MP's recorded price of $39.66 (16 analysts)
- **[high] `company_kpi_trend`:** MP: Magnetics Segment Adjusted EBITDA down 43.6% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[high] `company_kpi_trend`:** MP: Materials Segment Revenue up 322.0% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
