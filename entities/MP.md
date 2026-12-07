---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -50.76
quant_composite_score: 24.62
market_cap: 7070107928.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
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
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: e68f0497ff9f245cae7c735419b363ad115995fefb7d7f29eff7c8969318a74a
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.76 / 24.62 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.295 / 0.771 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6804 / 0.6753 / 1.008 |
| Primary 0.45d Spread / OI / DTE | 17.50% / 2 / 46 |
| 25d Skew Norm / 5d Delta | -0.0464 / -0.2587 |
| 25d Call Wing (Spread / OI) | 76.42% / 1.0 |
| 25d Put Wing (Spread / OI) | 26.44% / 0.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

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
