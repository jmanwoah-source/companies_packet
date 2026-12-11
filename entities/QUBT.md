---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 66.71
quant_composite_score: 83.36
market_cap: 1277625798.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 61.24
s5_dtc: 9.56
s5_pc_vol: 0.285
s5_em_5d_pct: 10.93
s5_div: 0.111
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 598c36b11ac15d2b57d5e8d5611f795f2573c2353d1ed673d0c4232e2aff3d05
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 66.71 / 83.36 |
| Market Cap | $1.28B (Sweet Spot $2B-$80B: No) |
| Price | 5.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.206 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7780 / 0.9978 / 0.780 |
| Primary 0.45d Spread / OI / DTE | 76.92% / 2932 / 35 |
| 25d Skew Norm / 5d Delta | -0.0130 / N/A |
| 25d Call Wing (Spread / OI) | 42.42% / 11708.0 |
| 25d Put Wing (Spread / OI) | 34.29% / 9894.0 |
| Risk Note |  | convexity_gate: spread 76.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14646 chars / No |
| Primary Risk | PiotroskiF=2/9 signals weak fundamentals despite fortress balance sheet. Thin short wing in debit spread amplifies downside risk if guidance misses. |
| Tribunal Summary | Strong balance sheet (AltmanZ 16.48) and record revenue support thesis, but PiotroskiF=2/9 indicates poor operational efficiency. The 45D debit spread has a thin short wing, leaving significant downside exposure if the Dirac-3 shipment or integration milestones slip. No major bull traps detected, but fundamental weakness warrants caution. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 61.24% | 9.56 | 0.2851 | 10.93% | 0.1111 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 201% above QUBT's recorded price of $5.52 (6 analysts)
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bullish (0.50) while the share price fell 6.0% on Dec 10
- **[medium] `price_sentiment_divergence`:** QUBT price down 6.0% with significantly lower volume (0 vs 9.79M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
