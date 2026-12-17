---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 15.84
quant_composite_score: 57.92
market_cap: 1239047399.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.53
s5_sv_pct: 61.03
s5_dtc: 9.56
s5_pc_vol: 0.246
s5_em_5d_pct: 12.03
s5_div: 0.093
s5_wc_mat: 0.863
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 3980c31afb40f7bec916f4736f81a1c5647a881a3444f3f55fa2bd75a1ecd0f5
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.84 / 57.92 |
| Market Cap | $1.24B (Sweet Spot $2B-$80B: No) |
| Price | 5.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.589 / 0.453 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7720 / 0.9558 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 19.78% / 17 / 43 |
| 25d Skew Norm / 5d Delta | 0.1745 / 0.1875 |
| 25d Call Wing (Spread / OI) | 186.67% / 2.0 |
| 25d Put Wing (Spread / OI) | 138.46% / 50.0 |
| Risk Note |  | convexity_gate: spread 19.8%; OI 17 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.82%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14646 chars / No |
| Primary Risk | PiotroskiF=2/9 signals weak fundamentals despite fortress balance sheet. Thin short wing in debit spread amplifies downside risk if guidance misses. |
| Tribunal Summary | Strong balance sheet (AltmanZ 16.48) and record revenue support thesis, but PiotroskiF=2/9 indicates poor operational efficiency. The 45D debit spread has a thin short wing, leaving significant downside exposure if the Dirac-3 shipment or integration milestones slip. No major bull traps detected, but fundamental weakness warrants caution. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 61.03% | 9.56 | 0.246 | 12.03% | 0.0934 | 0.863 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 230% above QUBT's recorded price of $5.05 (6 analysts)
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bullish (0.40) while the share price fell 2.9% on Dec 16
- **[medium] `price_sentiment_divergence`:** QUBT price down 2.9% with lower than average volume (5.65M vs 9.46M average, 0.6x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.863)
- [MODIFIED] Item 1A. Risk Factors. Other than the additional risk factor set forth below, there were no material changes to the risk factors disclosed in Part I, Item 1A, Risk Factors of our Annual Report on the 
<!-- STAGE5_END -->
