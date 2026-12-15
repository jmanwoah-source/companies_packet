---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -72.37
quant_composite_score: 13.81
market_cap: 14226118660.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 31.72
s5_sv_pct: 38.3
s5_dtc: 2.14
s5_pc_vol: 0.812
s5_em_5d_pct: 11.48
s5_div: 0.009
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 2bbb74c9cc467414ae97d7d2f5c8c359151b5f9bd90ebf70855a628ae1447f6e
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.37 / 13.81 |
| Market Cap | $14.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.58 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.119 / 0.897 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8140 / 0.8970 / 0.907 |
| Primary 0.45d Spread / OI / DTE | 8.59% / 1545 / 31 |
| 25d Skew Norm / 5d Delta | 0.0797 / -0.0011 |
| 25d Call Wing (Spread / OI) | 10.81% / 4653.0 |
| 25d Put Wing (Spread / OI) | 3.60% / 2739.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.72 | 38.3% | 2.14 | 0.8118 | 11.48% | 0.0093 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 105% above SMCI's recorded price of $21.20 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 99th percentile of its 1-year range (1.33): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMCI price down 6.3% with significantly lower volume (0 vs 37.38M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
