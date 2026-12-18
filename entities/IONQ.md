---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -85.5
quant_composite_score: 7.25
market_cap: 12541427000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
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
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 40791b1f27ff1f77d37176b2f12204387692941471487c8513e72cf908db5227
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.50 / 7.25 |
| Market Cap | $12.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 29.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.079 / 1.163 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8171 / 1.1449 / 0.714 |
| Primary 0.45d Spread / OI / DTE | 11.27% / 197 / 42 |
| 25d Skew Norm / 5d Delta | 0.0688 / N/A |
| 25d Call Wing (Spread / OI) | 57.51% / 1.0 |
| 25d Put Wing (Spread / OI) | 26.09% / 4.0 |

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
