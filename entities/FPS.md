---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -23.65
quant_composite_score: 38.17
market_cap: 5397202786.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.01
s5_sv_pct: 37.83
s5_dtc: 1.38
s5_pc_vol: 0.342
s5_em_5d_pct: 12.3
s5_div: 0.374
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: f949d299e3866630d90aa1b035e2828d5ef803b6b2b6e7465eb9518afd814447
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.65 / 38.17 |
| Market Cap | $5.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.525 / 0.730 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8861 / 1.6551 / 0.535 |
| Primary 0.45d Spread / OI / DTE | 185.54% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0500 / -0.0449 |
| 25d Call Wing (Spread / OI) | 161.90% / 0.0 |
| 25d Put Wing (Spread / OI) | 102.22% / 0.0 |
| Risk Note |  | convexity_gate: spread 185.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.01 | 37.83% | 1.38 | 0.342 | 12.3% | 0.3744 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NVT]], [[VRT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $40.00 sat 75% above FPS's price of $22.83 when this signal was computed (13 analysts)
- **[medium] `short_interest_spike`:** Short interest in FPS rose 27% to 17.52M shares (9.2% of float, ~1.4 days to cover)
- **[high] `company_kpi_trend`:** FPS: Custom Products Revenue up 72.5% year over year, Q1 FY2026 to Q1 FY2027 (favorable)
<!-- STAGE5_END -->
