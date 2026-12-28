---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 53.51
quant_composite_score: 76.75
market_cap: 3459821714.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.19
s5_sv_pct: 51.77
s5_dtc: 4.03
s5_pc_vol: 0.298
s5_em_5d_pct: 11.68
s5_div: -0.038
s5_wc_mat: 0.886
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 803622a030be6815a2389242b67c81cc495f92f1f64337f3214403a4214f4db3
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.51 / 76.75 |
| Market Cap | $3.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.861 / 0.353 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9593 / 1.1033 / 0.870 |
| Primary 0.45d Spread / OI / DTE | 40.96% / 290 / 53 |
| 25d Skew Norm / 5d Delta | -0.1234 / -0.0339 |
| 25d Call Wing (Spread / OI) | 74.16% / 566.0 |
| 25d Put Wing (Spread / OI) | 28.57% / 144.0 |
| Risk Note |  | convexity_gate: spread 41.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 15339 chars / No |
| Primary Risk | Thin short wing in illiquid options creates gamma risk. Piotroski F=2/9 indicates weak fundamentals despite balance sheet strength. |
| Tribunal Summary | Strong bookings growth and fortress balance sheet support thesis. However, thin short wing in low-liquidity options creates execution risk. Weak Piotroski score (2/9) highlights fundamental fragility despite recent revenue acceleration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.19 | 51.77% | 4.03 | 0.2982 | 11.68% | -0.0384 | 0.886 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.13 was 151% above QBTS's recorded price of $9.18 (17 analysts)
- **[medium] `price_sentiment_divergence`:** QBTS price up 2.4% with significantly lower volume (8.03M vs 20.16M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** QBTS shows unusual volume drop: 8.03M vs 20.16M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
