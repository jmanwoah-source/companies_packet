---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -75.04
quant_composite_score: 12.48
market_cap: 17179465184.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.67
s5_sv_pct: 45.54
s5_dtc: 2.14
s5_pc_vol: 0.31
s5_em_5d_pct: 9.35
s5_div: 0.036
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
- signal/sympathy_lag
wiki_state_hash: 15496423ceb4a2a37c0f10081b3ce1ed4f614f9e4e7f3f48aac37e6cc876c9c9
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.04 / 12.48 |
| Market Cap | $17.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 26.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.154 / 0.982 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7771 / 0.7716 / 1.007 |
| Primary 0.45d Spread / OI / DTE | 3.54% / 5643 / 57 |
| 25d Skew Norm / 5d Delta | 0.0448 / -0.0685 |
| 25d Call Wing (Spread / OI) | 5.71% / 2182.0 |
| 25d Put Wing (Spread / OI) | 8.38% / 2389.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.67 | 45.54% | 2.14 | 0.3103 | 9.35% | 0.0361 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.07 was 57% above SMCI's recorded price of $27.40 (15 analysts)
- **[medium] `options_skew_extreme`:** SMCI 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SMCI price up 5.5% with lower than average volume (22.30M vs 31.84M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
