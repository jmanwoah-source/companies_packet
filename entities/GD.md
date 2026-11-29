---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: GOLDEN
net_score: 77.83
quant_composite_score: 88.92
market_cap: 98188592640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.46
s5_sv_pct: 65.55
s5_dtc: 1.91
s5_pc_vol: 0.127
s5_em_5d_pct: 3.23
s5_div: -0.018
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
wiki_state_hash: e21a198b80a738f4b26022e9d04e3cb51d3db9c524de49c80365c8b27a5b3134
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 77.83 / 88.92 |
| Market Cap | $98.19B (Sweet Spot $2B-$80B: No) |
| Price | 363.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.994 / 0.109 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2157 / 0.2693 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 20.00% / 97 / 48 |
| 25d Skew Norm / 5d Delta | 0.2415 / N/A |
| 25d Call Wing (Spread / OI) | 31.58% / 248.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 264.0 |
| Risk Note |  | convexity_gate: spread 20.0%; OI 97 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (9.37%), JEDI (0.76%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | No dilution, strong balance sheet, record backlog. Only risk is minor IT segment headwind from gov shutdown/CR, not thesis-breaking. |
| Tribunal Summary | CALL thesis is robust. Q3 '26 results beat, margins expanding. Fortress balance sheet (AltmanZ 4.29). Risks are manageable (govt shutdown impact limited to IT). No dilution or churn. Strong momentum. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.46 | 65.55% | 1.91 | 0.127 | 3.23% | -0.0181 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 27% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 2nd percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
- **[medium] `company_kpi_trend`:** GD: Diluted EPS up 15.7% year over year, Q3 2025 to Q3 2026 (favorable)

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
