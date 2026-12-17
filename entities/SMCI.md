---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -83.77
quant_composite_score: 8.11
market_cap: 14226118660.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.64
s5_sv_pct: 42.48
s5_dtc: 2.14
s5_pc_vol: 0.761
s5_em_5d_pct: 11.27
s5_div: -0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: d50803930673492cb091494fd47ab5ef185432477d9eac43d876682b039c2a1a
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.77 / 8.11 |
| Market Cap | $14.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.58 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.110 / 1.141 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7345 / 0.9276 / 0.792 |
| Primary 0.45d Spread / OI / DTE | 18.83% / 52 / 43 |
| 25d Skew Norm / 5d Delta | 0.1214 / 0.0016 |
| 25d Call Wing (Spread / OI) | 9.09% / 227.0 |
| 25d Put Wing (Spread / OI) | 18.47% / 13.0 |
| Risk Note |  | convexity_gate: OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.64 | 42.48% | 2.14 | 0.7609 | 11.27% | -0.1122 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 89% above SMCI's recorded price of $23.04 (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMCI price up 9.2% with significantly lower volume (0 vs 31.74M average, 0.0x), weak move that may not be sustainable
- **[high] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 99th percentile of its 1-year range (1.33): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
