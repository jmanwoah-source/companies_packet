---
ticker: GD
name: "General Dynamics Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 54.26
quant_composite_score: 77.13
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
s5_d30: -14.58
s5_sv_pct: 59.33
s5_dtc: 2.55
s5_pc_vol: 0.817
s5_em_5d_pct: 3.16
s5_div: -0.061
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 17449ecdf1aadd5579526f235638d8a45f74b1b68e0cd57affde604a413d01e7
---

# General Dynamics Corporation (GD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.26 / 77.13 |
| Market Cap | $100.59B (Sweet Spot $2B-$80B: No) |
| Price | 372.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.700 / 0.183 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2292 / 0.2157 / 1.063 |
| Primary 0.45d Spread / OI / DTE | 44.81% / 5 / 43 |
| 25d Skew Norm / 5d Delta | 0.1588 / 0.1176 |
| 25d Call Wing (Spread / OI) | 103.11% / 0.0 |
| 25d Put Wing (Spread / OI) | 83.60% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.8%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HII]], [[LHX]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.58 | 59.33% | 2.55 | 0.8167 | 3.16% | -0.0608 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HII]], [[LHX]]

### PRO Anomalies
- **[medium] `mention_anomaly`:** GD experiencing significant mention volume spike: 16 mentions (2.1σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** GD price down 2.5% with significantly lower volume (0 vs 955.33K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** GD sentiment reads bullish (0.86) while the share price fell 0.6% on Dec 10

### Active Narratives
- General Dynamics Posts Q2 Earnings Beat, Revenue Increase *(sent=0.3888888888888889)*
- US Approves Record $8.6B Arms Sales to Middle East Allies Amid Iran Ceasefire *(sent=0.375)*
<!-- STAGE5_END -->
