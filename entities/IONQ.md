---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -80.26
quant_composite_score: 9.87
market_cap: 12541427000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.84
s5_sv_pct: 59.57
s5_dtc: 2.49
s5_pc_vol: 0.789
s5_em_5d_pct: 12.65
s5_div: 0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7a40b134130e57c0cfe1cc817c8da0d1bae6c899a2a8b9d3928c5f882fe104da
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.26 / 9.87 |
| Market Cap | $12.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 29.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.141 / 1.081 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9086 / 1.1951 / 0.760 |
| Primary 0.45d Spread / OI / DTE | 4.88% / 6572 / 31 |
| 25d Skew Norm / 5d Delta | 0.0288 / -0.0041 |
| 25d Call Wing (Spread / OI) | 8.45% / 14737.0 |
| 25d Put Wing (Spread / OI) | 14.29% / 8145.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.52%), QTUM (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 10078 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 4.09) and recent $2B capital raise provide liquidity cushion, mitigating immediate bankruptcy risk despite weak fundamentals (PiotroskiF 2). |
| Tribunal Summary | High AltmanZ (4.09) and recent $2B raise create a 'Fortress' scenario, reducing immediate downside risk. Weak PiotroskiF (2) and accumulated deficit ($1.19B) confirm fragility, but liquidity is strong. Bear trap risk is moderate due to cash runway. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.84 | 59.57% | 2.49 | 0.7894 | 12.65% | 0.0419 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[QNT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 88% above IONQ's recorded price of $28.40 (15 analysts)
- **[medium] `sentiment_price_divergence`:** IONQ sentiment reads bullish (0.70) while the share price fell 2.1% on Dec 14
- **[medium] `options_skew_extreme`:** IONQ 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
