---
ticker: QBTS
name: "D-Wave Quantum Inc."
pillar: AI_INFRA
tier: GOLDEN
net_score: 93.51
quant_composite_score: 96.76
market_cap: 2856802679.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.42
s5_sv_pct: 62.42
s5_dtc: 5.24
s5_pc_vol: 0.149
s5_em_5d_pct: 15.39
s5_div: -0.006
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2877bdf4971b93af1020c51fc408c907708d7e0e7396d820f3d64aa179567bce
---

# D-Wave Quantum Inc. (QBTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.51 / 96.76 |
| Market Cap | $2.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.470 / 0.027 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1529 / 1.4489 / 0.796 |
| Primary 0.45d Spread / OI / DTE | 64.55% / 49 / 49 |
| 25d Skew Norm / 5d Delta | 0.0296 / -0.0933 |
| 25d Call Wing (Spread / OI) | 145.68% / 5.0 |
| 25d Put Wing (Spread / OI) | 196.83% / 0.0 |
| Risk Note |  | convexity_gate: spread 64.6%; OI 49 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.42 | 62.42% | 5.24 | 0.1488 | 15.39% | -0.0059 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 was 122% above QBTS's $10.64 price on Dec 4 (17 analysts)
- **[medium] `sentisense_score_3std_deviation`:** QBTS SentiSense Score is significantly above, 3.1 standard deviations above baseline (current: 30.11, baseline: -16.44)
- **[high] `options_pc_ratio_extreme`:** QBTS put/call volume ratio fell to the 0th percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
