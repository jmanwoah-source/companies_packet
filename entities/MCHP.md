---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -72.6
quant_composite_score: 13.7
market_cap: 35107866178.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 38.17
s5_sv_pct: 29.06
s5_dtc: 2.26
s5_pc_vol: 0.418
s5_em_5d_pct: 6.39
s5_div: -0.097
s5_wc_mat: 0.284
s5_updated: "2026-12-24"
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
wiki_state_hash: b78bf30ce9bfe54f1d103fa1de629fd8af3cc126ca4876d2e0682cab9c86990b
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.60 / 13.70 |
| Market Cap | $35.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.51 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.236 / 1.018 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5361 / 0.6774 / 0.791 |
| Primary 0.45d Spread / OI / DTE | 8.85% / 601 / 57 |
| 25d Skew Norm / 5d Delta | 0.0673 / -0.1136 |
| 25d Call Wing (Spread / OI) | 31.88% / 81.0 |
| 25d Put Wing (Spread / OI) | 26.92% / 920.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.43%), DTCR (1.69%), ROBO (1.30%), QTUM (0.97%), SMH (0.83%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -4.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Strong balance sheet (Z=3.79) and management guidance of 'optimistic' March quarter with growing backlog create a floor. Non-recurring Q2 items masked underlying strength, reducing downside surprise risk. |
| Tribunal Summary | Fortress balance sheet (Z=3.79) and strong backlog growth contradict pure distress thesis. Management guides for sequential growth in Dec Q (ex-one-offs) and expects March Q to be stronger. High margin PCIe wins provide fundamental floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 38.17 | 29.06% | 2.26 | 0.4182 | 6.39% | -0.097 | 0.284 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $84.48 was 26% above MCHP's recorded price of $66.85 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 55,463 contracts, 27% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** MCHP price up 7.3% with significantly lower volume (0 vs 14.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
