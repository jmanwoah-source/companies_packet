---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 85.92
quant_composite_score: 92.96
market_cap: 1277625798.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.8
s5_sv_pct: 52.58
s5_dtc: 7.8
s5_pc_vol: 0.821
s5_em_5d_pct: 17.32
s5_div: 0.108
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 1560b4b706451f0a1eb958d83de7550a78706d7580a46e2c26a4c0b1fa8b69f3
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 85.92 / 92.96 |
| Market Cap | $1.28B (Sweet Spot $2B-$80B: No) |
| Price | 5.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.274 / 0.177 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9149 / 1.0347 / 0.884 |
| Primary 0.45d Spread / OI / DTE | 113.04% / 2622 / 39 |
| 25d Skew Norm / 5d Delta | -0.1595 / -1.0886 |
| 25d Call Wing (Spread / OI) | 48.28% / 11541.0 |
| 25d Put Wing (Spread / OI) | 33.77% / 9432.0 |
| Risk Note |  | convexity_gate: spread 113.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.8 | 52.58% | 7.8 | 0.8213 | 17.32% | 0.1077 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[IONQ]], [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.00 was 219% above QUBT's recorded price of $5.63 (6 analysts)
- **[high] `volume_spike_anomaly`:** QUBT shows unusual volume spike: 27.99M vs 9.01M average (3.1x normal), indicating increased interest or potential news catalyst
- **[medium] `volume_spike_anomaly`:** QUBT shows unusual volume spike: 19.90M vs 8.46M average (2.4x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
