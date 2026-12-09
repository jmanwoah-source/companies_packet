---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -83.27
quant_composite_score: 8.37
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
s5_d30: 3.04
s5_sv_pct: 53.74
s5_dtc: 1.45
s5_pc_vol: 1.713
s5_em_5d_pct: 13.06
s5_div: 0.169
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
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
wiki_state_hash: 830935bdccd06807bdb196c7e2c8704363409b7ff400b84ad2c722d8ed628ca9
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.27 / 8.37 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.127 / 1.145 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8536 / 0.9887 / 0.863 |
| Primary 0.45d Spread / OI / DTE | 3.26% / 4530 / 37 |
| 25d Skew Norm / 5d Delta | 0.1469 / 0.0556 |
| 25d Call Wing (Spread / OI) | 18.99% / 2824.0 |
| 25d Put Wing (Spread / OI) | 11.21% / 40683.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.04 | 53.74% | 1.45 | 1.7134 | 13.06% | 0.1692 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]], [[HPE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 95% above SMCI's recorded price of $22.34 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SMCI surged to 127% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** SMCI sentiment reads bearish (-0.39) while the share price rose 4.8% on Dec 8
<!-- STAGE5_END -->
