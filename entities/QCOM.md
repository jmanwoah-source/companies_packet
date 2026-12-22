---
ticker: QCOM
name: "QUALCOMM Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -73.3
quant_composite_score: 13.35
market_cap: 180669500000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.28
s5_sv_pct: 48.91
s5_dtc: 2.41
s5_pc_vol: 0.778
s5_em_5d_pct: 7.01
s5_div: -0.071
s5_wc_mat: 0.706
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6d324710b25d5506aea1368f07098f694f1f3c3648e7b62966e43dcc735002fe
---

# QUALCOMM Incorporated (QCOM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.30 / 13.35 |
| Market Cap | $180.67B (Sweet Spot $2B-$80B: No) |
| Price | 168.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.252 / 1.047 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5322 / 0.7059 / 0.754 |
| Primary 0.45d Spread / OI / DTE | 19.91% / 1085 / 59 |
| 25d Skew Norm / 5d Delta | 0.0291 / -0.1238 |
| 25d Call Wing (Spread / OI) | 32.40% / 2342.0 |
| 25d Put Wing (Spread / OI) | 8.40% / 947.0 |
| Risk Note |  | convexity_gate: spread 19.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (4.42%), XSD (2.65%), ROBO (1.45%), QTUM (1.18%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | FAIL / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 5.88) and $7.7B cash create a strong floor. High customer concentration in premium handsets limits downside volatility, acting as a bear trap for PUTs. |
| Tribunal Summary | QCOM is a high-quality tech giant with massive cash reserves and low AltmanZ distress risk. The PUT thesis relies on fundamental deterioration, but the balance sheet is a fortress. Customer concentration in premium smartphones provides a stable revenue floor. High probability of a bounce or range-bound action rather than a crash. The 'distress' metrics are absent; instead, we see a 'fortress' prof |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NXPI]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.28 | 48.91% | 2.41 | 0.7776 | 7.01% | -0.0706 | 0.706 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SWKS]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** QCOM price up 6.9% with significantly lower volume (0 vs 10.58M average, 0.0x), weak move that may not be sustainable
- **[high] `trending_stock_bullish`:** QCOM is trending bullish with a 5.9% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** QCOM price up 7.7% with significantly lower volume (0 vs 10.36M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-04, mat=0.706)
- [MODIFIED] RISKS RELATED TO REVENUE AND CUSTOMER CONCENTRATION
- [MODIFIED] RISKS RELATED TO DIVERSIFICATION AND OTHER STRATEGIC INITIATIVES •Our growth depends in part on the continued expansion of our business in industries and applications beyond mobile handsets, including
<!-- STAGE5_END -->
