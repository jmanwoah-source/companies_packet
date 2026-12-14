---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -80.75
quant_composite_score: 9.62
market_cap: 32381305807.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 36.39
s5_dtc: 2.26
s5_pc_vol: 0.899
s5_em_5d_pct: 7.91
s5_div: -0.089
s5_wc_mat: 0.284
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 9dbe72efdf7eab82c8c642840cc0a307765a9f3e6f7ad95bad366ca5eca7c3d4
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.75 / 9.62 |
| Market Cap | $32.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 59.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.151 / 1.103 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6396 / 0.8181 / 0.782 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 673 / 32 |
| 25d Skew Norm / 5d Delta | 0.0921 / -0.1335 |
| 25d Call Wing (Spread / OI) | 23.08% / 2389.0 |
| 25d Put Wing (Spread / OI) | 6.45% / 4773.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.51%), DTCR (1.61%), ROBO (1.22%), QTUM (0.92%), SMH (0.84%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -4.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Strong balance sheet (Z=3.79) and management guidance of 'optimistic' March quarter with growing backlog create a floor. Non-recurring Q2 items masked underlying strength, reducing downside surprise risk. |
| Tribunal Summary | Fortress balance sheet (Z=3.79) and strong backlog growth contradict pure distress thesis. Management guides for sequential growth in Dec Q (ex-one-offs) and expects March Q to be stronger. High margin PCIe wins provide fundamental floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 36.39% | 2.26 | 0.8991 | 7.91% | -0.089 | 0.284 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 was 42% above MCHP's recorded price of $59.50 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 55,493 contracts, 26% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** MCHP sentiment reads bullish (0.20) while the share price fell 6.1% on Dec 10
<!-- STAGE5_END -->
