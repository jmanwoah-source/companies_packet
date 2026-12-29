---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -70.17
quant_composite_score: 14.91
market_cap: 18247413519.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.4
s5_sv_pct: 39.51
s5_dtc: 2.76
s5_pc_vol: 0.727
s5_em_5d_pct: 10.1
s5_div: 0.158
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: be62e6ec0e0deece95a1d26646b422ed64bc079160c9336911d4ba76b58356be
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.17 / 14.91 |
| Market Cap | $18.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.68 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.182 / 0.922 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7866 / 0.7818 / 1.006 |
| Primary 0.45d Spread / OI / DTE | 10.67% / 1443 / 52 |
| 25d Skew Norm / 5d Delta | 0.0526 / 0.0078 |
| 25d Call Wing (Spread / OI) | 8.51% / 2378.0 |
| 25d Put Wing (Spread / OI) | 6.37% / 2445.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: DTCR (2.31%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.4 | 39.51% | 2.76 | 0.7266 | 10.1% | 0.1584 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.07 was 61% above SMCI's recorded price of $26.73 (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMCI price down 3.4% with lower than average volume (19.37M vs 29.98M average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** SMCI shows unusual volume drop: 14.64M vs 30.46M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
