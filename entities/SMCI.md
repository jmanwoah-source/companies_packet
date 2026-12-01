---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -73.96
quant_composite_score: 13.02
market_cap: 15663233520.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 53.43
s5_sv_pct: 40.75
s5_dtc: 1.45
s5_pc_vol: 0.515
s5_em_5d_pct: 11.0
s5_div: 0.159
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 8b1a54cd2fb7dece779f39bf9b8a32874fdc7e9f5920fd3a5a014fdfd6502878
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -73.96 / 13.02 |
| Market Cap | $15.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.76 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.189 / 0.996 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7531 / 1.0307 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 9.84% / 1702 / 45 |
| 25d Skew Norm / 5d Delta | 0.0831 / N/A |
| 25d Call Wing (Spread / OI) | 6.99% / 4030.0 |
| 25d Put Wing (Spread / OI) | 11.38% / 4023.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 53.43 | 40.75% | 1.45 | 0.5152 | 11.0% | 0.159 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 sits 83% above current price $23.78 for SMCI (15 analysts)
- **[medium] `sentiment_price_divergence`:** SMCI sentiment reads bearish (-0.29) while the share price rose 1.9% on Nov 27
- **[medium] `volume_drop_anomaly`:** SMCI shows unusual volume drop: 21.68M vs 46.79M average (0.5x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
