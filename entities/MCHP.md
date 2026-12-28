---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.71
quant_composite_score: 10.65
market_cap: 36626250097.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -37.15
s5_sv_pct: 22.99
s5_dtc: 3.33
s5_pc_vol: 0.035
s5_em_5d_pct: 6.32
s5_div: -0.077
s5_wc_mat: 0.284
s5_updated: "2026-12-28"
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
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 6451ebd79e65b67dd2319a600f461a61e8ab2dedbf19c1ecacc650c8aabec2da
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.71 / 10.65 |
| Market Cap | $36.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 67.30 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.178 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5633 / 0.6754 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 12.00% / 1030 / 53 |
| 25d Skew Norm / 5d Delta | 0.1191 / 0.0359 |
| 25d Call Wing (Spread / OI) | 56.72% / 109.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 921.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.75%), DTCR (1.75%), ROBO (1.41%), QTUM (1.23%), SMH (1.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -4.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Strong balance sheet (Z=3.79) and management guidance of 'optimistic' March quarter with growing backlog create a floor. Non-recurring Q2 items masked underlying strength, reducing downside surprise risk. |
| Tribunal Summary | Fortress balance sheet (Z=3.79) and strong backlog growth contradict pure distress thesis. Management guides for sequential growth in Dec Q (ex-one-offs) and expects March Q to be stronger. High margin PCIe wins provide fundamental floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.15 | 22.99% | 3.33 | 0.0347 | 6.32% | -0.0775 | 0.284 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** MCHP put/call volume ratio fell to the 3rd percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $84.48 was 25% above MCHP's recorded price of $67.30 (25 analysts)
- **[medium] `options_pc_ratio_extreme`:** MCHP put/call volume ratio fell to the 3rd percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
