---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 43.82
quant_composite_score: 71.91
market_cap: 3256302790.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.58
s5_sv_pct: 55.42
s5_dtc: 5.22
s5_pc_vol: 0.336
s5_em_5d_pct: 13.54
s5_div: 0.017
s5_wc_mat: 0.886
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 439fbd1ace2f40cc1eaeef7141bef0b82a5fa3bacbb726f4ebd1c6a5697f4746
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.82 / 71.91 |
| Market Cap | $3.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.740 / 0.340 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0247 / 1.2417 / 0.825 |
| Primary 0.45d Spread / OI / DTE | 71.91% / 1952 / 32 |
| 25d Skew Norm / 5d Delta | 0.1100 / -0.0143 |
| 25d Call Wing (Spread / OI) | 47.62% / 7873.0 |
| 25d Put Wing (Spread / OI) | 63.16% / 6861.0 |
| Risk Note |  | convexity_gate: spread 71.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.56%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 15339 chars / No |
| Primary Risk | Thin short wing in illiquid options creates gamma risk. Piotroski F=2/9 indicates weak fundamentals despite balance sheet strength. |
| Tribunal Summary | Strong bookings growth and fortress balance sheet support thesis. However, thin short wing in low-liquidity options creates execution risk. Weak Piotroski score (2/9) highlights fundamental fragility despite recent revenue acceleration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.58 | 55.42% | 5.22 | 0.3361 | 13.54% | 0.0167 | 0.886 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 was 174% above QBTS's recorded price of $8.64 (17 analysts)
- **[medium] `price_sentiment_divergence`:** QBTS price down 7.3% with lower than average volume (18.32M vs 24.27M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bullish (0.29) while the share price fell 4.3% on Dec 9

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
