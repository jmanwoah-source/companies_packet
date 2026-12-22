---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -83.26
quant_composite_score: 8.37
market_cap: 16997023221.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.4
s5_sv_pct: 46.85
s5_dtc: 2.49
s5_pc_vol: 0.56
s5_em_5d_pct: 12.16
s5_div: -0.051
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 016cc040281a698336409de592286fe8c438b45f3e67762a603d46963bf5a01b
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.26 / 8.37 |
| Market Cap | $17.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 36.72 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.090 / 1.107 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7897 / 1.0975 / 0.720 |
| Primary 0.45d Spread / OI / DTE | 15.15% / 257 / 59 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 12.17% / 428.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.4 | 46.85% | 2.49 | 0.5596 | 12.16% | -0.051 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $53.46 was 61% above IONQ's recorded price of $33.05 (15 analysts)
- **[medium] `price_sentiment_divergence`:** IONQ price up 10.3% with significantly lower volume (0 vs 33.18M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** IONQ sentiment reads bearish (-0.26) while the share price rose 4.8% on Dec 15

### Active Narratives
- IonQ Reports 336% Revenue Growth and Raises Full-Year Guidance *(sent=0.2916666666666667)*
- IonQ shares plunge 9% after $2 billion capital raise priced at $40 per share *(sent=-0.07142857142857142)*
<!-- STAGE5_END -->
