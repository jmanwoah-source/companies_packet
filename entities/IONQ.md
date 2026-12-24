---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -81.73
quant_composite_score: 9.14
market_cap: 16997023221.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.74
s5_sv_pct: 52.05
s5_dtc: 2.49
s5_pc_vol: 0.574
s5_em_5d_pct: 10.79
s5_div: 0.211
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 33629b6c49def6b118b257526e61993d29dd8b4cd1ff75be209e0a12c12a3229
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.73 / 9.14 |
| Market Cap | $17.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.72 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.171 / 1.147 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7727 / 1.1386 / 0.679 |
| Primary 0.45d Spread / OI / DTE | 10.39% / 445 / 57 |
| 25d Skew Norm / 5d Delta | 0.0362 / -0.0326 |
| 25d Call Wing (Spread / OI) | 4.62% / 1591.0 |
| 25d Put Wing (Spread / OI) | 17.46% / 642.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.41%), QTUM (0.78%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 10078 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 4.09) and recent $2B capital raise provide liquidity cushion, mitigating immediate bankruptcy risk despite weak fundamentals (PiotroskiF 2). |
| Tribunal Summary | High AltmanZ (4.09) and recent $2B raise create a 'Fortress' scenario, reducing immediate downside risk. Weak PiotroskiF (2) and accumulated deficit ($1.19B) confirm fragility, but liquidity is strong. Bear trap risk is moderate due to cash runway. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.74 | 52.05% | 2.49 | 0.5736 | 10.79% | 0.2113 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 71% above IONQ's recorded price of $31.21 (15 analysts)
- **[medium] `price_sentiment_divergence`:** IONQ price down 4.6% with lower than average volume (20.54M vs 35.40M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** IONQ price down 9.7% with lower than average volume (26.37M vs 35.35M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
