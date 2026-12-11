---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -78.67
quant_composite_score: 10.67
market_cap: 16170838310.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 73.23
s5_sv_pct: 55.65
s5_dtc: 2.14
s5_pc_vol: 1.334
s5_em_5d_pct: 12.16
s5_div: 0.088
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 396fe390c7b8065e103305ca396532444310737ec692446a55e45ace2e4208f9
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.67 / 10.67 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.178 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8396 / 0.9743 / 0.862 |
| Primary 0.45d Spread / OI / DTE | 6.49% / 1872 / 35 |
| 25d Skew Norm / 5d Delta | 0.1198 / -0.0697 |
| 25d Call Wing (Spread / OI) | 16.00% / 2718.0 |
| 25d Put Wing (Spread / OI) | 7.14% / 2696.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 73.23 | 55.65% | 2.14 | 1.3337 | 12.16% | 0.088 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 94% above SMCI's recorded price of $22.37 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 99th percentile of its 1-year range (1.33): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMCI price down 6.3% with significantly lower volume (0 vs 37.38M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
