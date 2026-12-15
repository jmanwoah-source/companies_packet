---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 64.59
quant_composite_score: 82.3
market_cap: 100588181760.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 46.93
s5_dtc: 2.55
s5_pc_vol: 0.281
s5_em_5d_pct: 3.16
s5_div: -0.321
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: fc0b4e3ace9fee0e145868bb79fab6c89d46e20a0ee1783b35072488f771ac79
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.59 / 82.30 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 372.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.693 / 0.040 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2343 / 0.1968 / 1.190 |
| Primary 0.45d Spread / OI / DTE | 29.73% / 92 / 31 |
| 25d Skew Norm / 5d Delta | 0.0030 / 0.0132 |
| 25d Call Wing (Spread / OI) | 37.97% / 314.0 |
| 25d Put Wing (Spread / OI) | 27.85% / 906.0 |
| Risk Note |  | convexity_gate: spread 29.7%; OI 92 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.70%), JEDI (0.72%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-11 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 55% / -8.0 |
| 10-K Corpus / Degraded | 14255 chars / No |
| Primary Risk | Extreme short squeeze pressure (149% vol) and anomalous call skew (0.10 PC ratio) signal crowded long positioning vulnerable to reversal. |
| Tribunal Summary | Despite strong Q3 earnings beat and raised guidance, the setup faces severe risk from extreme short volume (149% of avg) and put/call ratio at 1st percentile (0.10). This indicates a crowded long trade susceptible to sharp reversal, contradicting the bullish call thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 46.93% | 2.55 | 0.2814 | 3.16% | -0.3208 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]], [[LMT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** GD sentiment reads bullish (0.86) while the share price fell 0.6% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 149% of volume, well above its 20-day avg of 17%
- **[high] `options_pc_ratio_extreme`:** GD put/call volume ratio fell to the 1st percentile of its 1-year range (0.10): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
