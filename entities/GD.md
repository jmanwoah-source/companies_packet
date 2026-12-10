---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 61.7
quant_composite_score: 80.85
market_cap: 101904172640.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.84
s5_sv_pct: 45.78
s5_dtc: 2.55
s5_pc_vol: 0.101
s5_em_5d_pct: 2.89
s5_div: -0.19
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 3e60817aa225f5f88f4d0a77229cdba0dfec604973ac8d403ecbcfc535ff4f30
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 61.70 / 80.85 |
| Market Cap | $101.90B (Sweet Spot $2B-$80B: No) |
| Price | 377.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.634 / 0.021 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2355 / 0.1935 / 1.217 |
| Primary 0.45d Spread / OI / DTE | 25.13% / 316 / 36 |
| 25d Skew Norm / 5d Delta | -0.0102 / -0.0511 |
| 25d Call Wing (Spread / OI) | 68.61% / 229.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 108.0 |
| Risk Note |  | convexity_gate: spread 25.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.84 | 45.78% | 2.55 | 0.1005 | 2.89% | -0.1896 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 149% of volume, well above its 20-day avg of 17%
- **[high] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 1st percentile of its 1-year range (0.10): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 136% of volume, well above its 20-day avg of 16%

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
