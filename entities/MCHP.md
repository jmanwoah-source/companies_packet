---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -78.71
quant_composite_score: 10.65
market_cap: 36626250097.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -66.88
s5_sv_pct: 21.76
s5_dtc: 3.33
s5_pc_vol: 0.177
s5_em_5d_pct: 6.87
s5_div: -0.283
s5_wc_mat: 0.284
s5_updated: "2026-12-29"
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
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f7af12fb2ae4f1d6de6ffd70535ce731ff4be2e9a6cc12b22fcc22f07b290bf9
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
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.178 / 1.082 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5497 / 0.6603 / 0.833 |
| Primary 0.45d Spread / OI / DTE | 35.56% / 1036 / 52 |
| 25d Skew Norm / 5d Delta | 0.1337 / 0.0664 |
| 25d Call Wing (Spread / OI) | 74.51% / 110.0 |
| 25d Put Wing (Spread / OI) | 86.32% / 989.0 |
| Risk Note |  | convexity_gate: spread 35.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 37, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -66.88 | 21.76% | 3.33 | 0.1768 | 6.87% | -0.2828 | 0.284 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** MCHP put/call volume ratio fell to the 3rd percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $84.48 was 25% above MCHP's recorded price of $67.30 (25 analysts)
- **[medium] `options_pc_ratio_extreme`:** MCHP put/call volume ratio fell to the 3rd percentile of its 1-year range (0.03): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
