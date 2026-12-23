---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -74.36
quant_composite_score: 12.82
market_cap: 17179465184.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 21.88
s5_sv_pct: 44.99
s5_dtc: 2.14
s5_pc_vol: 0.701
s5_em_5d_pct: 9.69
s5_div: -0.004
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ceb4a1741822905003e3f50e9b37a7429fa068254ad080298ae9f9f59867f5a0
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.36 / 12.82 |
| Market Cap | $17.18B (Sweet Spot $2B-$80B: Yes) |
| Price | 26.06 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.133 / 0.948 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7695 / 0.8168 / 0.942 |
| Primary 0.45d Spread / OI / DTE | 3.32% / 5502 / 58 |
| 25d Skew Norm / 5d Delta | 0.0801 / -0.0332 |
| 25d Call Wing (Spread / OI) | 9.90% / 2133.0 |
| 25d Put Wing (Spread / OI) | 4.00% / 2291.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.88 | 44.99% | 2.14 | 0.7005 | 9.69% | -0.0045 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HPE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.07 was 65% above SMCI's recorded price of $25.98 (15 analysts)
- **[medium] `analyst_called_it`:** SMCI rose 20.8% over the 5 sessions to Dec 18. Vijay Rakesh at Mizuho Securities raised its price target to $43 on Oct 6, 66 days before the move began. Of the 5 firms that published a price target on SMCI in the 90 days before the move, 3 had revised upward, 2 had revised downward and 0 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** SMCI price up 10.4% with significantly lower volume (0 vs 32.04M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
