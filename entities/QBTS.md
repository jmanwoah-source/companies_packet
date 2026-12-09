---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 53.27
quant_composite_score: 76.64
market_cap: 3584194390.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 34.84
s5_sv_pct: 58.42
s5_dtc: 5.24
s5_pc_vol: 0.383
s5_em_5d_pct: 14.64
s5_div: -0.094
s5_wc_mat: 0.886
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7549cb3b0367fab636cdeb9a78c181c5509ddd3ce698a9aebc4f18a73d4c0cfe
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.27 / 76.64 |
| Market Cap | $3.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.51 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.814 / 0.309 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0682 / 1.2588 / 0.849 |
| Primary 0.45d Spread / OI / DTE | 29.74% / 7924 / 37 |
| 25d Skew Norm / 5d Delta | 0.1243 / 0.0947 |
| 25d Call Wing (Spread / OI) | 41.67% / 2653.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 1539.0 |
| Risk Note |  | convexity_gate: spread 29.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.60%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 15339 chars / No |
| Primary Risk | Thin short wing in illiquid options creates gamma risk. Piotroski F=2/9 indicates weak fundamentals despite balance sheet strength. |
| Tribunal Summary | Strong bookings growth and fortress balance sheet support thesis. However, thin short wing in low-liquidity options creates execution risk. Weak Piotroski score (2/9) highlights fundamental fragility despite recent revenue acceleration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.84 | 58.42% | 5.24 | 0.3829 | 14.64% | -0.094 | 0.886 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RGTI]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bullish (0.48) while the share price fell 2.2% on Dec 8
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 was 144% above QBTS's recorded price of $9.72 (17 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QBTS surged to 86% of volume, well above its 20-day avg of 22%

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
