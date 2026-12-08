---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.05
quant_composite_score: 84.02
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
s5_d30: 23.09
s5_sv_pct: 42.79
s5_dtc: 1.91
s5_pc_vol: 0.405
s5_em_5d_pct: 3.03
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 636e1d0571335f050b64da2ff198019a95e31af615e6f4600945f70cb79189ff
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.05 / 84.02 |
| Market Cap | $101.90B (Sweet Spot $2B-$80B: No) |
| Price | 377.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.828 / 0.122 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2177 / 0.2086 / 1.044 |
| Primary 0.45d Spread / OI / DTE | 24.08% / 319 / 38 |
| 25d Skew Norm / 5d Delta | 0.1612 / 0.0804 |
| 25d Call Wing (Spread / OI) | 75.00% / 229.0 |
| 25d Put Wing (Spread / OI) | 50.60% / 105.0 |
| Risk Note |  | convexity_gate: spread 24.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.09 | 42.79% | 1.91 | 0.4045 | 3.03% | None | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 167% of volume, well above its 20-day avg of 16%
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 18 mentions (2.4σ above its recent baseline)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 27% of volume, well above its 20-day avg of 16%

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
