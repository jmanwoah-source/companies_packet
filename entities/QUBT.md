---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 70.02
quant_composite_score: 85.01
market_cap: 1257201939.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 68.37
s5_dtc: 6.7
s5_pc_vol: 1.333
s5_em_5d_pct: 10.24
s5_div: 0.041
s5_wc_mat: 0.863
s5_updated: "2026-12-28"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 1e68b3606ab1d96cb4990225057d5effe4501d6a1829ae66402f8df0fac3a43e
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.02 / 85.01 |
| Market Cap | $1.26B (Sweet Spot $2B-$80B: No) |
| Price | 5.54 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.825 / 0.087 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 12.50% / 639.0 |
| 25d Put Wing (Spread / OI) | 141.67% / 17.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.05%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14646 chars / No |
| Primary Risk | PiotroskiF=2/9 signals weak fundamentals despite fortress balance sheet. Thin short wing in debit spread amplifies downside risk if guidance misses. |
| Tribunal Summary | Strong balance sheet (AltmanZ 16.48) and record revenue support thesis, but PiotroskiF=2/9 indicates poor operational efficiency. The 45D debit spread has a thin short wing, leaving significant downside exposure if the Dirac-3 shipment or integration milestones slip. No major bull traps detected, but fundamental weakness warrants caution. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 68.37% | 6.7 | 1.3329 | 10.24% | 0.0414 | 0.863 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 200% above QUBT's recorded price of $5.54 (6 analysts)
- **[medium] `price_sentiment_divergence`:** QUBT price down 3.8% with lower than average volume (5.81M vs 9.93M average, 0.6x), weak move that may not be sustainable
- **[high] `options_pc_ratio_extreme`:** QUBT put/call volume ratio reached the 100th percentile of its 1-year range (4.47): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-09, mat=0.863)
- [MODIFIED] Item 1A. Risk Factors. Other than the additional risk factor set forth below, there were no material changes to the risk factors disclosed in Part I, Item 1A, Risk Factors of our Annual Report on the 
<!-- STAGE5_END -->
