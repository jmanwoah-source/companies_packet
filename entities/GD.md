---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 84.47
quant_composite_score: 92.24
market_cap: 101904172640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 46.25
s5_dtc: 1.91
s5_pc_vol: 0.384
s5_em_5d_pct: 2.89
s5_div: 0.633
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ec9b0335ef150ac3e0d1f6a7671ecff5ce089e8c86f95f652a831c891be64521
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 84.47 / 92.24 |
| Market Cap | $101.90B (Sweet Spot $2B-$80B: No) |
| Price | 377.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.121 / 0.069 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2210 / 0.2041 / 1.083 |
| Primary 0.45d Spread / OI / DTE | 32.77% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1208 / 0.0400 |
| 25d Call Wing (Spread / OI) | 61.73% / 0.0 |
| 25d Put Wing (Spread / OI) | 33.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 32.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.73%), JEDI (0.68%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14264 chars / No |
| Primary Risk | No bull traps found. Strong fundamentals, fortress balance sheet, and accelerating backlog conversion support CALL thesis. Thin short wing poses gamma risk but not fundamental risk. |
| Tribunal Summary | CALL thesis is robust. Q3 beat, margin expansion, and strong defense demand (Marine/Aerospace) drive upside. Risks are limited to short squeeze volatility and potential FY27 budget delays, but current data supports bullish continuation. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.25% | 1.91 | 0.3839 | 2.89% | 0.6327 | None |

### PRO Anomalies
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 18 mentions (2.4σ above its recent baseline)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 27% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 2nd percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
