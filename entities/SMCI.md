---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -66.49
quant_composite_score: 16.76
market_cap: 18247413519.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -27.01
s5_sv_pct: 31.73
s5_dtc: 2.76
s5_pc_vol: 0.562
s5_em_5d_pct: 10.1
s5_div: 0.23
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: bef7beb2e50e323d8f2c46d6b009e31f1bf4c0b0142ea0a4b99d4deebd85a8f4
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.49 / 16.76 |
| Market Cap | $18.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.68 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.226 / 0.907 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8195 / 0.7419 / 1.105 |
| Primary 0.45d Spread / OI / DTE | 18.34% / 2133 / 50 |
| 25d Skew Norm / 5d Delta | 0.0400 / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 4240.0 |
| 25d Put Wing (Spread / OI) | 17.08% / 2439.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 33, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -27.01 | 31.73% | 2.76 | 0.562 | 10.1% | 0.23 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.07 was 65% above SMCI's recorded price of $26.07 (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMCI price down 3.4% with lower than average volume (19.37M vs 29.98M average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** SMCI shows unusual volume drop: 14.64M vs 30.46M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
