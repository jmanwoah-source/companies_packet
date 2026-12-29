---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 53.51
quant_composite_score: 76.75
market_cap: 3459821714.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.32
s5_sv_pct: 59.39
s5_dtc: 4.03
s5_pc_vol: 0.335
s5_em_5d_pct: 12.03
s5_div: 0.173
s5_wc_mat: 0.886
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 66b69cc3fa3f9e444210d29fe92be39a737fc004e3ab60b8c6ffaaeda2cf69a3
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
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.861 / 0.353 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8705 / 1.0972 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 18.40% / 316 / 52 |
| 25d Skew Norm / 5d Delta | -0.1283 / -0.1497 |
| 25d Call Wing (Spread / OI) | 25.00% / 567.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 291.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.32 | 59.39% | 4.03 | 0.3352 | 12.03% | 0.1731 | 0.886 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QUBT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.13 was 165% above QBTS's recorded price of $8.72 (17 analysts)
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bullish (0.09) while the share price fell 5.0% on Dec 28
- **[medium] `price_sentiment_divergence`:** QBTS price down 5.0% with lower than average volume (13.97M vs 17.98M average, 0.8x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
