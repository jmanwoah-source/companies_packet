---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: GOLDEN
net_score: 88.83
quant_composite_score: 94.41
market_cap: 101904172640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.29
s5_sv_pct: 51.31
s5_dtc: 1.91
s5_pc_vol: 0.819
s5_em_5d_pct: 2.96
s5_div: 0.233
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 0fdb5344fc118fdfc9017e2ba7db1c4a5e051951d5d5972f7663c467ca641165
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 88.83 / 94.41 |
| Market Cap | $101.90B (Sweet Spot $2B-$80B: No) |
| Price | 377.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.225 / 0.023 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2178 / 0.2235 / 0.974 |
| Primary 0.45d Spread / OI / DTE | 32.04% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.0409 / -0.2006 |
| 25d Call Wing (Spread / OI) | 85.71% / 0.0 |
| 25d Put Wing (Spread / OI) | 57.14% / 1.0 |
| Risk Note |  | convexity_gate: spread 32.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.29 | 51.31% | 1.91 | 0.8193 | 2.96% | 0.2334 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]]

### PRO Anomalies
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 18 mentions (2.4σ above its recent baseline)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 27% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 2nd percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
