---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -86.76
quant_composite_score: 6.62
market_cap: 166545500000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.39
s5_sv_pct: 49.65
s5_dtc: 2.41
s5_pc_vol: 0.566
s5_em_5d_pct: 7.56
s5_div: -0.054
s5_wc_mat: 0.706
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 25c4ac473d1978529f393a1f6e249c1434e066a582c4006a9d4049de8c5cd68f
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.76 / 6.62 |
| Market Cap | $166.55B (Sweet Spot $2B-$80B: No) |
| Price | 155.65 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.114 / 1.239 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4762 / 0.7371 / 0.646 |
| Primary 0.45d Spread / OI / DTE | 25.77% / 60 / 43 |
| 25d Skew Norm / 5d Delta | 0.1529 / 0.1081 |
| 25d Call Wing (Spread / OI) | 41.19% / 38.0 |
| 25d Put Wing (Spread / OI) | 41.71% / 3.0 |
| Risk Note |  | convexity_gate: spread 25.8%; OI 60 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.52%), XSD (2.75%), ROBO (1.37%), QTUM (1.13%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.39 | 49.65% | 2.41 | 0.5658 | 7.56% | -0.0541 | 0.706 |

### PRO Anomalies
- **[high] `trending_stock_bullish`:** QCOM is trending bullish with a 5.9% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** QCOM price up 7.7% with significantly lower volume (0 vs 10.36M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $185.43 was 27% above QCOM's recorded price of $145.98 (28 analysts)

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
