---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -84.55
quant_composite_score: 7.72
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
s5_d30: -9.87
s5_sv_pct: 35.27
s5_dtc: 2.26
s5_pc_vol: 0.268
s5_em_5d_pct: 8.11
s5_div: -0.125
s5_wc_mat: 0.284
s5_updated: "2026-12-10"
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
- signal/sympathy_lag
wiki_state_hash: 239902e103a9009d188671fcb27dff9eae18e82d856e0da0e53405f779409d3e
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -84.55 / 7.72 |
| Market Cap | $34.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.098 / 1.152 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6422 / 0.7810 / 0.822 |
| Primary 0.45d Spread / OI / DTE | 14.49% / 535 / 36 |
| 25d Skew Norm / 5d Delta | 0.0537 / 0.0142 |
| 25d Call Wing (Spread / OI) | 28.57% / 1115.0 |
| 25d Put Wing (Spread / OI) | 17.02% / 2647.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.87 | 35.27% | 2.26 | 0.2675 | 8.11% | -0.125 | 0.284 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SLAB]], [[STM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 was 39% above MCHP's recorded price of $60.91 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MCHP surged to 47% of volume, well above its 20-day avg of 13%
- **[medium] `sentiment_price_divergence`:** MCHP sentiment reads bullish (0.58) while the share price fell 2.9% on Dec 9
<!-- STAGE5_END -->
