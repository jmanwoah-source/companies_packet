---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 49.05
quant_composite_score: 74.53
market_cap: 1239047399.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.84
s5_sv_pct: 47.45
s5_dtc: 9.56
s5_pc_vol: 0.224
s5_em_5d_pct: 11.55
s5_div: 0.008
s5_wc_mat: 0.863
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: ba2ad666cb86d3358188f1c8c36919639e7c2c847bd65f67107d6cf8a3d910fb
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.05 / 74.53 |
| Market Cap | $1.24B (Sweet Spot $2B-$80B: No) |
| Price | 5.46 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.713 / 0.256 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 3031.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.84 | 47.45% | 9.56 | 0.2241 | 11.55% | 0.0078 | 0.863 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[QNT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 215% above QUBT's recorded price of $5.28 (6 analysts)
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bullish (0.40) while the share price fell 3.3% on Dec 14
- **[medium] `price_sentiment_divergence`:** QUBT price down 3.3% with lower than average volume (7.07M vs 9.62M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.863)
- [MODIFIED] Item 1A. Risk Factors. Other than the additional risk factor set forth below, there were no material changes to the risk factors disclosed in Part I, Item 1A, Risk Factors of our Annual Report on the 
<!-- STAGE5_END -->
