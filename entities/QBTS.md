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
s5_action: "VETO_SQUEEZE"
s5_d30: 35.55
s5_sv_pct: 46.92
s5_dtc: 5.24
s5_pc_vol: 0.297
s5_em_5d_pct: 12.23
s5_div: 0.015
s5_wc_mat: null
s5_updated: "2026-12-03"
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
wiki_state_hash: 1b4d0e56dc065cc8ac11d82e8395981708b091ce113bd7dd3139b1bb6963b3fc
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
| IV 45d / RV 20d / Vol Ratio | 1.0706 / 1.3672 / 0.783 |
| Primary 0.45d Spread / OI / DTE | 19.09% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 198.63% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.1%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 35.55 | 46.92% | 5.24 | 0.2975 | 12.23% | 0.0152 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $23.72 sat 152% above QBTS's price of $9.38 when this signal was computed (17 analysts)
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bearish (-0.14) while the share price rose 6.6% on Dec 2
- **[medium] `sentiment_price_divergence`:** QBTS sentiment reads bearish (-0.22) while the share price rose 8.4% on Dec 1

### SEC Item 1A Risk Diff (10-Q 2026-11-16, mat=0.886)
- [MODIFIED] Item 1A. Risk Factors Except as set forth below, there have been no material changes from the risk factors set forth in our Annual Report on Form 10-K for the year ended December 31, 2025, as filed wi

### Active Narratives
- IonQ jumps over 10% after NVIDIA research center deal and quantum breakthrough *(sent=0.5555555555555556)*
- U.S. Government Awards $100 Million Grants to D‑Wave and Rigetti for Quantum Computing R&D *(sent=0.5)*
<!-- STAGE5_END -->
