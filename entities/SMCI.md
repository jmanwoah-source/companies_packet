---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -74.19
quant_composite_score: 12.91
market_cap: 16170838310.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -40.87
s5_sv_pct: 48.9
s5_dtc: 1.45
s5_pc_vol: 0.315
s5_em_5d_pct: 11.34
s5_div: -0.081
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 93cd8e0c86e300aa48ab538db9ff7e1c894808e4df217c0c25ca9f79c2d69204
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.19 / 12.91 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.172 / 0.984 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8531 / 1.0099 / 0.845 |
| Primary 0.45d Spread / OI / DTE | 9.26% / 4104 / 39 |
| 25d Skew Norm / 5d Delta | 0.1148 / 0.0571 |
| 25d Call Wing (Spread / OI) | 13.95% / 17232.0 |
| 25d Put Wing (Spread / OI) | 4.58% / 33091.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -40.87 | 48.9% | 1.45 | 0.3148 | 11.34% | -0.0814 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SMCI sentiment reads bullish (1.00) while the share price fell 4.8% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 77% above SMCI's recorded price of $24.53 (15 analysts)
- **[medium] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 98th percentile of its 1-year range (0.89): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
