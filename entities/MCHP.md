---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -68.73
quant_composite_score: 15.63
market_cap: 34013976688.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 50.51
s5_dtc: 1.83
s5_pc_vol: 0.179
s5_em_5d_pct: 8.11
s5_div: -0.421
s5_wc_mat: 0.284
s5_updated: "2026-12-07"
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
wiki_state_hash: da88efac21d47841139f2f66dd17bba982de461e9de7808dde59672fca96f29e
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.73 / 15.63 |
| Market Cap | $34.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.226 / 0.943 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6313 / 0.7775 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 16.87% / 555 / 39 |
| 25d Skew Norm / 5d Delta | 0.1045 / 0.0739 |
| 25d Call Wing (Spread / OI) | 21.54% / 3629.0 |
| 25d Put Wing (Spread / OI) | 25.24% / 754.0 |
| Risk Note |  | convexity_gate: spread 16.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.59%), DTCR (1.82%), ROBO (1.35%), QTUM (1.00%), SMH (0.87%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -4.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Strong balance sheet (Z=3.79) and management guidance of 'optimistic' March quarter with growing backlog create a floor. Non-recurring Q2 items masked underlying strength, reducing downside surprise risk. |
| Tribunal Summary | Fortress balance sheet (Z=3.79) and strong backlog growth contradict pure distress thesis. Management guides for sequential growth in Dec Q (ex-one-offs) and expects March Q to be stronger. High margin PCIe wins provide fundamental floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 50.51% | 1.83 | 0.1794 | 8.11% | -0.4213 | 0.284 |

### PRO Anomalies
- **[medium] `analyst_rating_acceleration`:** 3 analyst rating actions on MCHP in the last 7 days (reiterating only)
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 was 36% above MCHP's recorded price of $62.50 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 51,312 contracts, 26% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
