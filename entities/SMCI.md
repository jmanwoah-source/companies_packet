---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -83.35
quant_composite_score: 8.33
market_cap: 16170838310.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -64.42
s5_sv_pct: 42.29
s5_dtc: 2.14
s5_pc_vol: 0.667
s5_em_5d_pct: 11.34
s5_div: 0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 10823754b57052bd6b186a1d372ccfe98459ba92d4302c2ee5201a8c7dc76371
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.35 / 8.33 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.113 / 1.132 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8664 / 1.0245 / 0.846 |
| Primary 0.45d Spread / OI / DTE | 0.55% / 2752 / 36 |
| 25d Skew Norm / 5d Delta | 0.0808 / -0.0105 |
| 25d Call Wing (Spread / OI) | 9.52% / 5342.0 |
| 25d Put Wing (Spread / OI) | 5.76% / 40667.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -64.42 | 42.29% | 2.14 | 0.6672 | 11.34% | 0.175 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 82% above SMCI's recorded price of $23.87 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SMCI surged to 103% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** SMCI price up 6.8% with significantly lower volume (0 vs 37.29M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
