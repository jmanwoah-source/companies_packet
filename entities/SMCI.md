---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -71.22
quant_composite_score: 14.39
market_cap: 14226118660.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.17
s5_sv_pct: 38.71
s5_dtc: 2.14
s5_pc_vol: 0.411
s5_em_5d_pct: 11.75
s5_div: 0.023
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 44e919891992508ec58a4602ff62b32573d51d86101b5db05b611155aa3dd19e
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.22 / 14.39 |
| Market Cap | $14.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.58 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.183 / 0.941 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8361 / 0.8970 / 0.932 |
| Primary 0.45d Spread / OI / DTE | 4.26% / 2434 / 32 |
| 25d Skew Norm / 5d Delta | 0.0445 / -0.1024 |
| 25d Call Wing (Spread / OI) | 14.40% / 2721.0 |
| 25d Put Wing (Spread / OI) | 15.96% / 2738.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.17 | 38.71% | 2.14 | 0.4113 | 11.75% | 0.0232 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 102% above SMCI's recorded price of $21.58 (15 analysts)
- **[high] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 99th percentile of its 1-year range (1.33): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMCI price down 6.3% with significantly lower volume (0 vs 37.38M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
