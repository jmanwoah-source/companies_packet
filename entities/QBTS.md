---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: GOLDEN
net_score: 76.22
quant_composite_score: 88.11
market_cap: 2856802679.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.22
s5_sv_pct: 51.58
s5_dtc: 5.24
s5_pc_vol: 0.241
s5_em_5d_pct: 13.2
s5_div: 0.061
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: bf3f73fe2961945c8a2e67697d5ee358f44b138c512810be8520e38d02c5927a
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 76.22 / 88.11 |
| Market Cap | $2.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.58 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.877 / 0.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.45%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13900 chars / No |
| Primary Risk | PiotroskiF=1/9 indicates severe fundamental weakness despite revenue growth. Thin short wing in 45D spread amplifies downside risk if execution stalls or RPO conversion delays. |
| Tribunal Summary | High growth bookings mask underlying profitability issues (Piotroski 1/9). Thin short wing creates gamma risk. Reliance on large enterprise deals (Fortune 100) introduces execution risk. No immediate dilution, but fundamental health is fragile. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.22 | 51.58% | 5.24 | 0.2412 | 13.2% | 0.0609 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 sits 169% above current price $8.80 for QBTS (17 analysts)
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bearish (-0.22) while the share price rose 8.4% on Dec 1
- **[medium] `options_pc_ratio_extreme`:** QBTS put/call volume ratio fell to the 4th percentile of its 1-year range (0.24): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
