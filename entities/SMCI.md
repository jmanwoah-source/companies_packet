---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -77.93
quant_composite_score: 11.04
market_cap: 17179465184.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.42
s5_sv_pct: 38.46
s5_dtc: 2.14
s5_pc_vol: 0.64
s5_em_5d_pct: 10.24
s5_div: -0.22
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 981c01a64427a9970ebf2fedb106aef118dcf5ea4c6aeabad7d364650e45b761
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.93 / 11.04 |
| Market Cap | $17.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 26.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.203 / 1.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7865 / 0.9194 / 0.855 |
| Primary 0.45d Spread / OI / DTE | 9.09% / 1089 / 59 |
| 25d Skew Norm / 5d Delta | 0.0217 / -0.0997 |
| 25d Call Wing (Spread / OI) | 40.00% / 2071.0 |
| 25d Put Wing (Spread / OI) | 31.29% / 2713.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.17%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.42 | 38.46% | 2.14 | 0.6398 | 10.24% | -0.2199 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 71% above SMCI's recorded price of $25.44 (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMCI price up 10.4% with significantly lower volume (0 vs 32.04M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** SMCI price up 9.2% with significantly lower volume (0 vs 31.74M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
