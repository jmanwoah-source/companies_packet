---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: GOLDEN
net_score: 83.47
quant_composite_score: 91.73
market_cap: 2856802679.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.46
s5_sv_pct: 47.22
s5_dtc: 5.24
s5_pc_vol: 0.206
s5_em_5d_pct: 11.96
s5_div: 0.071
s5_wc_mat: 0.886
s5_updated: "2026-11-30"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 39be0b362fc1be257b1073a25db60df25aea5fa3c5f239655f5d92a179be55ce
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 83.47 / 91.73 |
| Market Cap | $2.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.053 / 0.030 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8164 / 1.2537 / 0.651 |
| Primary 0.45d Spread / OI / DTE | 70.97% / 1947 / 46 |
| 25d Skew Norm / 5d Delta | 0.1251 / N/A |
| 25d Call Wing (Spread / OI) | 134.69% / 4092.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 6540.0 |
| Risk Note |  | convexity_gate: spread 71.0% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-10 (days: -20, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-11-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.46 | 47.22% | 5.24 | 0.206 | 11.96% | 0.0707 | 0.886 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** QBTS put/call volume ratio fell to the 1st percentile of its 1-year range (0.21): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_anomaly`:** QBTS showing significant sentiment anomaly: -1.00 (2.6σ below its recent baseline)
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 sits 212% above current price $7.58 for QBTS (17 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
