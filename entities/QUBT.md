---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 71.73
quant_composite_score: 85.86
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
s5_d30: 10.99
s5_sv_pct: 62.4
s5_dtc: 7.8
s5_pc_vol: 0.383
s5_em_5d_pct: 15.19
s5_div: 0.082
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: fc3f772f6e2d22f829c6c2b9902c3c0a5a110ae08f745fa361f6f593820b9b65
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.73 / 85.86 |
| Market Cap | $1.28B (Sweet Spot $2B-$80B: No) |
| Price | 5.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.970 / 0.204 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8332 / 1.0347 / 0.805 |
| Primary 0.45d Spread / OI / DTE | 90.00% / 2892 / 38 |
| 25d Skew Norm / 5d Delta | 0.0132 / -0.9159 |
| 25d Call Wing (Spread / OI) | 16.22% / 11496.0 |
| 25d Put Wing (Spread / OI) | 30.14% / 9622.0 |
| Risk Note |  | convexity_gate: spread 90.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.99 | 62.4% | 7.8 | 0.3825 | 15.19% | 0.0823 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 203% above QUBT's recorded price of $5.49 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QUBT surged to 92% of volume, well above its 20-day avg of 25%
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bullish (0.43) while the share price fell 1.5% on Dec 7
<!-- STAGE5_END -->
