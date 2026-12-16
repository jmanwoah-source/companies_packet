---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 69.57
quant_composite_score: 84.78
market_cap: 100588181760.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.24
s5_sv_pct: 55.13
s5_dtc: 2.55
s5_pc_vol: 1.949
s5_em_5d_pct: 3.16
s5_div: 0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 363e2f2e759a2f30e21807623d95c7623f211f64b66d94b8bb681ba69c650350
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.57 / 84.78 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 372.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.895 / 0.165 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2124 / 0.2144 / 0.991 |
| Primary 0.45d Spread / OI / DTE | 36.26% / 315 / 30 |
| 25d Skew Norm / 5d Delta | 0.2001 / 0.1589 |
| 25d Call Wing (Spread / OI) | 49.41% / 319.0 |
| 25d Put Wing (Spread / OI) | 34.15% / 285.0 |
| Risk Note |  | convexity_gate: spread 36.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.24 | 55.13% | 2.55 | 1.9489 | 3.16% | 0.0277 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** GD price down 2.5% with significantly lower volume (0 vs 955.33K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** GD sentiment reads bullish (0.86) while the share price fell 0.6% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GD surged to 149% of volume, well above its 20-day avg of 17%

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
