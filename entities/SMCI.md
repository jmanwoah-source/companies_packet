---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -58.31
quant_composite_score: 20.84
market_cap: 16170838310.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.16
s5_sv_pct: 49.32
s5_dtc: 1.45
s5_pc_vol: 0.892
s5_em_5d_pct: 10.86
s5_div: -0.011
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d3f0093d8729f170b741473b4e6533fc40354b02c0b935ecf3942c9f73608df4
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.31 / 20.84 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.310 / 0.878 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8306 / 1.0295 / 0.807 |
| Primary 0.45d Spread / OI / DTE | 55.42% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.0913 / -0.0956 |
| 25d Call Wing (Spread / OI) | 89.58% / 0.0 |
| 25d Put Wing (Spread / OI) | 61.37% / 0.0 |
| Risk Note |  | convexity_gate: spread 55.4%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.27%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.16 | 49.32% | 1.45 | 0.8919 | 10.86% | -0.0106 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]], [[HPE]], [[PENG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 68% above SMCI's $25.93 price on Dec 4 (15 analysts)
- **[medium] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 98th percentile of its 1-year range (0.89): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMCI price up 7.8% with lower than average volume (30.50M vs 45.23M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
