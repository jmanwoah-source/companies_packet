---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 6.88
quant_composite_score: 53.44
market_cap: 3927161467.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 41.13
s5_sv_pct: 54.81
s5_dtc: 5.22
s5_pc_vol: 0.192
s5_em_5d_pct: 13.54
s5_div: 0.212
s5_wc_mat: 0.886
s5_updated: "2026-12-18"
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
wiki_state_hash: a458ed68c9795e069bd53ef2fdb1712ae0abe4a4720baf22c2a81d16eec31a4d
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 6.88 / 53.44 |
| Market Cap | $3.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.649 / 0.591 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9158 / 1.0933 / 0.838 |
| Primary 0.45d Spread / OI / DTE | 61.82% / 907 / 59 |
| 25d Skew Norm / 5d Delta | -0.0476 / 0.1907 |
| 25d Call Wing (Spread / OI) | 151.65% / 46.0 |
| 25d Put Wing (Spread / OI) | 80.00% / 217.0 |
| Risk Note |  | convexity_gate: spread 61.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.54%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 15339 chars / No |
| Primary Risk | Thin short wing in illiquid options creates gamma risk. Piotroski F=2/9 indicates weak fundamentals despite balance sheet strength. |
| Tribunal Summary | Strong bookings growth and fortress balance sheet support thesis. However, thin short wing in low-liquidity options creates execution risk. Weak Piotroski score (2/9) highlights fundamental fragility despite recent revenue acceleration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 41.13 | 54.81% | 5.22 | 0.1922 | 13.54% | 0.2118 | 0.886 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 was 154% above QBTS's recorded price of $9.32 (17 analysts)
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bearish (-0.07) while the share price rose 7.2% on Dec 17
- **[medium] `options_pc_ratio_extreme`:** QBTS put/call volume ratio fell to the 1st percentile of its 1-year range (0.19): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
