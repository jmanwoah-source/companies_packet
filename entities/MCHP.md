---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.18
quant_composite_score: 11.41
market_cap: 35107866178.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.51
s5_sv_pct: 54.31
s5_dtc: 2.26
s5_pc_vol: 1.411
s5_em_5d_pct: 7.77
s5_div: -0.193
s5_wc_mat: 0.284
s5_updated: "2026-12-18"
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
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6d1949af710ba1e950d60848fbfcaf5ad7a5df8c898d7664af2794c40a768ba8
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.18 / 11.41 |
| Market Cap | $35.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.51 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.200 / 1.071 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5695 / 0.8353 / 0.682 |
| Primary 0.45d Spread / OI / DTE | 17.78% / 984 / 59 |
| 25d Skew Norm / 5d Delta | 0.1136 / 0.0450 |
| 25d Call Wing (Spread / OI) | 50.00% / 11.0 |
| 25d Put Wing (Spread / OI) | 98.99% / 78.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 44, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.51 | 54.31% | 2.26 | 1.4114 | 7.77% | -0.1931 | 0.284 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LSCC]], [[SLAB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $84.88 was 33% above MCHP's recorded price of $63.60 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** MCHP has a large call open-interest wall at the $65 strike for 2026-12-18: 55,463 contracts, 27% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** MCHP price up 7.3% with significantly lower volume (0 vs 14.02M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
