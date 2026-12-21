---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -7.27
quant_composite_score: 46.36
market_cap: 1402438264.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.11
s5_sv_pct: 61.24
s5_dtc: 9.56
s5_pc_vol: 0.926
s5_em_5d_pct: 11.13
s5_div: 0.056
s5_wc_mat: 0.863
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: d8bcdef397f51117b14910ec460b7eb9d32a82c193b9b39a00b0f20075278fb0
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.27 / 46.36 |
| Market Cap | $1.40B (Sweet Spot $2B-$80B: No) |
| Price | 6.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.592 / 0.654 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8473 / 1.0595 / 0.800 |
| Primary 0.45d Spread / OI / DTE | 27.45% / 36 / 60 |
| 25d Skew Norm / 5d Delta | -0.0588 / -0.2333 |
| 25d Call Wing (Spread / OI) | 102.22% / 385.0 |
| 25d Put Wing (Spread / OI) | 121.74% / 312.0 |
| Risk Note |  | convexity_gate: spread 27.5%; OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.79%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14646 chars / No |
| Primary Risk | PiotroskiF=2/9 signals weak fundamentals despite fortress balance sheet. Thin short wing in debit spread amplifies downside risk if guidance misses. |
| Tribunal Summary | Strong balance sheet (AltmanZ 16.48) and record revenue support thesis, but PiotroskiF=2/9 indicates poor operational efficiency. The 45D debit spread has a thin short wing, leaving significant downside exposure if the Dirac-3 shipment or integration milestones slip. No major bull traps detected, but fundamental weakness warrants caution. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.11 | 61.24% | 9.56 | 0.9257 | 11.13% | 0.056 | 0.863 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 196% above QUBT's recorded price of $5.63 (6 analysts)
- **[medium] `price_sentiment_divergence`:** QUBT price up 11.5% with significantly lower volume (0 vs 9.34M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bullish (0.40) while the share price fell 2.9% on Dec 16

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.863)
- [MODIFIED] Item 1A. Risk Factors. Other than the additional risk factor set forth below, there were no material changes to the risk factors disclosed in Part I, Item 1A, Risk Factors of our Annual Report on the 
<!-- STAGE5_END -->
